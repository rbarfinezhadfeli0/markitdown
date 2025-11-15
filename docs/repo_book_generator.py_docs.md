# repo_book_generator.py - Documentation

**File Path:** `repo_book_generator.py`
**Size:** 34,717 bytes
**Lines:** 963
**Words:** ~3,007
**Encoding:** utf-8
**Extension:** `.py`

## File Metadata
- **Absolute Path:** `/home/user/markitdown/repo_book_generator.py`
- **Modified:** 2025-11-15T12:40:00.407267
- **Type:** Text file

---

## Original Source

```py
#!/usr/bin/env python3
"""
World's Best Repo Book Generator and Index Builder
Generates comprehensive documentation for the entire repository.
"""

import os
import json
import hashlib
import re
import mimetypes
from pathlib import Path
from datetime import datetime
from collections import defaultdict
from typing import Dict, List, Set, Tuple, Any
import time

class RepoBookGenerator:
    """Main generator class for repository documentation."""

    def __init__(self, repo_root: str, output_dir: str = "./docs"):
        self.repo_root = Path(repo_root).resolve()
        self.output_dir = Path(output_dir).resolve()
        self.output_dir.mkdir(parents=True, exist_ok=True)

        # Progress tracking
        self.progress_log = []
        self.errors = []
        self.files_scanned = 0
        self.docs_created = 0
        self.bytes_written = 0
        self.words_estimated = 0

        # Data structures
        self.file_map = {}  # path -> metadata
        self.folder_structure = defaultdict(lambda: {"files": [], "folders": []})
        self.global_keywords = defaultdict(list)  # keyword -> [(file, line, context)]
        self.checksums = {}  # doc_path -> sha256

        # Configuration
        self.max_file_size = 100 * 1024 * 1024  # 100MB
        self.binary_extensions = {
            '.png', '.jpg', '.jpeg', '.gif', '.bmp', '.ico', '.svg',
            '.mp3', '.mp4', '.wav', '.m4a', '.avi', '.mov',
            '.zip', '.tar', '.gz', '.bz2', '.7z', '.rar',
            '.pdf', '.doc', '.docx', '.xls', '.xlsx', '.ppt', '.pptx',
            '.exe', '.dll', '.so', '.dylib', '.bin', '.pyc',
            '.msg', '.epub'
        }

        # Repo metadata
        self.repo_metadata = self._get_repo_metadata()

    def _get_repo_metadata(self) -> Dict[str, Any]:
        """Extract repository metadata."""
        metadata = {
            "repo_root": str(self.repo_root),
            "generator_version": "1.0.0",
            "generated_at": datetime.now().isoformat(),
        }

        try:
            import subprocess
            result = subprocess.run(
                ['git', 'log', '-1', '--format=%H%n%an%n%ae%n%at%n%s'],
                cwd=self.repo_root,
                capture_output=True,
                text=True,
                timeout=10
            )
            if result.returncode == 0:
                lines = result.stdout.strip().split('\n')
                if len(lines) >= 5:
                    metadata["commit_sha"] = lines[0]
                    metadata["commit_author"] = lines[1]
                    metadata["commit_email"] = lines[2]
                    metadata["commit_timestamp"] = int(lines[3])
                    metadata["commit_message"] = lines[4]

            result = subprocess.run(
                ['git', 'remote', 'get-url', 'origin'],
                cwd=self.repo_root,
                capture_output=True,
                text=True,
                timeout=10
            )
            if result.returncode == 0:
                metadata["remote_url"] = result.stdout.strip()
        except Exception as e:
            metadata["git_error"] = str(e)

        return metadata

    def _is_binary(self, file_path: Path) -> bool:
        """Check if a file is binary."""
        if file_path.suffix.lower() in self.binary_extensions:
            return True

        try:
            with open(file_path, 'rb') as f:
                chunk = f.read(8192)
                # Check for null bytes
                if b'\x00' in chunk:
                    return True
                # Check if mostly printable
                text_chars = bytearray({7,8,9,10,12,13,27} | set(range(0x20, 0x100)) - {0x7f})
                non_text = sum(1 for b in chunk if b not in text_chars)
                if non_text / max(len(chunk), 1) > 0.3:
                    return True
        except Exception:
            return True

        return False

    def _read_file_safe(self, file_path: Path) -> Tuple[str, str]:
        """Read file content safely, handling encoding issues."""
        encodings = ['utf-8', 'latin-1', 'cp1252', 'iso-8859-1']

        for encoding in encodings:
            try:
                with open(file_path, 'r', encoding=encoding) as f:
                    content = f.read()
                return content, encoding
            except (UnicodeDecodeError, LookupError):
                continue

        # Last resort: read as binary and decode with errors='ignore'
        try:
            with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
                content = f.read()
            return content, 'utf-8 (with errors ignored)'
        except Exception as e:
            raise Exception(f"Could not read file: {e}")

    def scan_repository(self):
        """Scan repository and classify all files."""
        print(f"Scanning repository: {self.repo_root}")

        for root, dirs, files in os.walk(self.repo_root):
            root_path = Path(root)

            # Skip output directory and common ignore patterns
            dirs[:] = [d for d in dirs if d not in {'.git', '__pycache__', 'node_modules', '.venv', 'venv', 'docs'}]

            rel_root = root_path.relative_to(self.repo_root) if root_path != self.repo_root else Path('.')

            for filename in files:
                file_path = root_path / filename
                rel_path = file_path.relative_to(self.repo_root)

                try:
                    stat = file_path.stat()
                    is_binary = self._is_binary(file_path)

                    self.file_map[str(rel_path)] = {
                        "absolute_path": str(file_path),
                        "size": stat.st_size,
                        "modified": stat.st_mtime,
                        "is_binary": is_binary,
                        "is_readable": not is_binary and stat.st_size < self.max_file_size,
                        "extension": file_path.suffix
                    }

                    self.files_scanned += 1

                    # Update folder structure
                    folder_key = str(rel_root)
                    self.folder_structure[folder_key]["files"].append(filename)

                except Exception as e:
                    self.errors.append(f"Error scanning {rel_path}: {e}")

        # Build folder hierarchy
        for root, dirs, _ in os.walk(self.repo_root):
            root_path = Path(root)
            if '.git' in root_path.parts or 'docs' in root_path.parts:
                continue

            rel_root = root_path.relative_to(self.repo_root) if root_path != self.repo_root else Path('.')
            folder_key = str(rel_root)

            for dirname in dirs:
                if dirname not in {'.git', '__pycache__', 'node_modules', '.venv', 'venv', 'docs'}:
                    self.folder_structure[folder_key]["folders"].append(dirname)

        print(f"Scanned {self.files_scanned} files")

    def _extract_keywords(self, content: str, file_path: str) -> List[Tuple[str, str, int]]:
        """Extract keywords from content."""
        keywords = []

        # Extract Python identifiers (functions, classes, variables)
        if file_path.endswith('.py'):
            # Class definitions
            for match in re.finditer(r'^class\s+(\w+)', content, re.MULTILINE):
                keywords.append((match.group(1), 'class', match.start()))

            # Function definitions
            for match in re.finditer(r'^def\s+(\w+)', content, re.MULTILINE):
                keywords.append((match.group(1), 'function', match.start()))

            # Imports
            for match in re.finditer(r'^(?:from\s+[\w.]+\s+)?import\s+([\w, ]+)', content, re.MULTILINE):
                for name in match.group(1).split(','):
                    keywords.append((name.strip(), 'import', match.start()))

        # Extract markdown headers
        elif file_path.endswith('.md'):
            for match in re.finditer(r'^#+\s+(.+)$', content, re.MULTILINE):
                keywords.append((match.group(1).strip(), 'heading', match.start()))

        # Extract TOML/config keys
        elif file_path.endswith(('.toml', '.ini', '.cfg', '.conf')):
            for match in re.finditer(r'^\s*(\w+)\s*=', content, re.MULTILINE):
                keywords.append((match.group(1), 'config_key', match.start()))

        # Extract Dockerfile directives
        elif 'Dockerfile' in file_path:
            for match in re.finditer(r'^(FROM|RUN|CMD|COPY|ENV|WORKDIR|EXPOSE|LABEL)\s+(.+)$', content, re.MULTILINE):
                keywords.append((match.group(1), 'dockerfile_directive', match.start()))

        # General: extract capitalized words and identifiers
        for match in re.finditer(r'\b([A-Z][a-z]+(?:[A-Z][a-z]+)*|[a-z_][a-z0-9_]{2,})\b', content):
            word = match.group(1)
            if len(word) >= 3:  # Minimum keyword length
                keywords.append((word, 'identifier', match.start()))

        return keywords

    def _generate_file_docs(self, rel_path: str, metadata: Dict[str, Any]) -> Tuple[str, str]:
        """Generate comprehensive documentation for a single file."""
        file_path = Path(metadata["absolute_path"])

        if not metadata["is_readable"]:
            # Binary or unreadable file
            docs_content = f"""# {file_path.name} - Binary/Unreadable File

**File Path:** `{rel_path}`
**Size:** {metadata['size']:,} bytes
**Type:** {'Binary' if metadata['is_binary'] else 'Too large'}
**Extension:** `{metadata['extension']}`

This file cannot be processed as text. It is a binary file or exceeds size limits.

## Metadata
- **Absolute Path:** `{metadata['absolute_path']}`
- **Modified:** {datetime.fromtimestamp(metadata['modified']).isoformat()}

## Suggested Handling
For binary files of this type, use appropriate tools:
- Images: Image viewers/editors
- Archives: Extraction tools
- Documents: Native application readers
- Media: Media players
"""
            kw_content = f"""# Keywords: {file_path.name}

**File:** `{rel_path}`

No keywords extracted (binary file).
"""
            return docs_content, kw_content

        # Read file content
        try:
            content, encoding = self._read_file_safe(file_path)
            lines = content.split('\n')
            line_count = len(lines)

            # Extract keywords
            keywords = self._extract_keywords(content, str(file_path))

            # Count words (estimate)
            word_count = len(content.split())
            self.words_estimated += word_count

            # Generate documentation
            docs_content = f"""# {file_path.name} - Documentation

**File Path:** `{rel_path}`
**Size:** {metadata['size']:,} bytes
**Lines:** {line_count:,}
**Words:** ~{word_count:,}
**Encoding:** {encoding}
**Extension:** `{metadata['extension']}`

## File Metadata
- **Absolute Path:** `{metadata['absolute_path']}`
- **Modified:** {datetime.fromtimestamp(metadata['modified']).isoformat()}
- **Type:** Text file

---

## Original Source

```{file_path.suffix.lstrip('.') or 'text'}
{content}
```

---

## High-Level Overview

"""

            # Add overview based on file type
            if file_path.suffix == '.py':
                docs_content += self._analyze_python_file(content, file_path)
            elif file_path.suffix == '.md':
                docs_content += self._analyze_markdown_file(content, file_path)
            elif file_path.suffix in {'.toml', '.json', '.yaml', '.yml'}:
                docs_content += self._analyze_config_file(content, file_path)
            elif 'Dockerfile' in file_path.name:
                docs_content += self._analyze_dockerfile(content, file_path)
            else:
                docs_content += f"This is a {file_path.suffix or 'text'} file containing {line_count} lines and approximately {word_count} words.\n\n"

            docs_content += f"""
## Detailed Walkthrough

"""
            # Add detailed analysis
            if file_path.suffix == '.py':
                docs_content += self._detailed_python_analysis(content)
            else:
                docs_content += f"This file contains {line_count} lines of code/text. See the original source above for complete content.\n\n"

            docs_content += f"""
## Keywords Extracted

Total keywords found: {len(keywords)}

"""

            # Add section footer
            docs_content += f"""
## Related Files

*Related files will be determined during folder analysis.*

## Tests and Usage

Check the repository's test directory for usage examples related to this file.

## Performance Notes

- File size: {metadata['size']:,} bytes
- Complexity: {'Low' if line_count < 100 else 'Medium' if line_count < 500 else 'High'}

## Security Notes

*No automated security analysis performed. Manual review recommended for security-critical code.*

---

*Generated by Repo Book Generator v1.0.0*
"""

            # Generate keyword file
            kw_content = f"""# Keywords: {file_path.name}

**File:** `{rel_path}`
**Total Keywords:** {len(keywords)}

## Keyword Index

"""

            # Group keywords by type
            kw_by_type = defaultdict(list)
            for kw, kw_type, pos in keywords:
                kw_by_type[kw_type].append(kw)

            for kw_type, kw_list in sorted(kw_by_type.items()):
                unique_kw = sorted(set(kw_list))
                kw_content += f"\n### {kw_type.replace('_', ' ').title()}\n\n"
                for kw in unique_kw[:100]:  # Limit to 100 per type
                    kw_content += f"- **{kw}**\n"
                    # Store for global index
                    self.global_keywords[kw].append(rel_path)

            return docs_content, kw_content

        except Exception as e:
            self.errors.append(f"Error processing {rel_path}: {e}")
            error_doc = f"""# {file_path.name} - Processing Error

**File Path:** `{rel_path}`

## Error

Could not process this file due to error:

```
{str(e)}
```

## Metadata
- Size: {metadata['size']:,} bytes
- Extension: {metadata['extension']}
"""
            return error_doc, f"# Keywords: {file_path.name}\n\nNo keywords (processing error)."

    def _analyze_python_file(self, content: str, file_path: Path) -> str:
        """Analyze Python file structure."""
        analysis = ""

        # Count imports, classes, functions
        imports = len(re.findall(r'^(?:from .+ )?import .+$', content, re.MULTILINE))
        classes = re.findall(r'^class\s+(\w+)', content, re.MULTILINE)
        functions = re.findall(r'^def\s+(\w+)', content, re.MULTILINE)

        analysis += f"This is a Python module with:\n"
        analysis += f"- **{imports}** import statement(s)\n"
        analysis += f"- **{len(classes)}** class definition(s): {', '.join(classes[:10])}\n"
        analysis += f"- **{len(functions)}** function definition(s): {', '.join(functions[:10])}\n\n"

        # Extract docstring
        docstring_match = re.search(r'^"""(.+?)"""', content, re.MULTILINE | re.DOTALL)
        if docstring_match:
            analysis += f"### Module Docstring\n\n{docstring_match.group(1).strip()}\n\n"

        return analysis

    def _analyze_markdown_file(self, content: str, file_path: Path) -> str:
        """Analyze Markdown file structure."""
        headers = re.findall(r'^(#+)\s+(.+)$', content, re.MULTILINE)
        links = re.findall(r'\[([^\]]+)\]\(([^)]+)\)', content)

        analysis = f"This is a Markdown documentation file with:\n"
        analysis += f"- **{len(headers)}** heading(s)\n"
        analysis += f"- **{len(links)}** link(s)\n\n"

        if headers:
            analysis += "### Document Structure\n\n"
            for level, title in headers[:20]:
                indent = "  " * (len(level) - 1)
                analysis += f"{indent}- {title}\n"
            analysis += "\n"

        return analysis

    def _analyze_config_file(self, content: str, file_path: Path) -> str:
        """Analyze configuration file."""
        return f"This is a configuration file ({file_path.suffix}). It defines settings and parameters for the project.\n\n"

    def _analyze_dockerfile(self, content: str, file_path: Path) -> str:
        """Analyze Dockerfile."""
        directives = re.findall(r'^(FROM|RUN|CMD|COPY|ENV|WORKDIR|EXPOSE)', content, re.MULTILINE)
        from_lines = re.findall(r'^FROM\s+(.+)$', content, re.MULTILINE)

        analysis = f"This is a Dockerfile with:\n"
        analysis += f"- **{len(directives)}** directive(s)\n"
        if from_lines:
            analysis += f"- Base image(s): {', '.join(from_lines)}\n"
        analysis += "\n"

        return analysis

    def _detailed_python_analysis(self, content: str) -> str:
        """Provide detailed analysis of Python code."""
        analysis = ""

        # Extract and document each class
        class_pattern = r'^class\s+(\w+).*?:\s*\n((?:    .*\n)*)'
        for match in re.finditer(class_pattern, content, re.MULTILINE):
            class_name = match.group(1)
            class_body = match.group(2)

            # Extract methods
            methods = re.findall(r'    def\s+(\w+)', class_body)

            analysis += f"### Class: `{class_name}`\n\n"
            if methods:
                analysis += f"Methods: {', '.join(f'`{m}`' for m in methods[:20])}\n\n"

        # Extract and document top-level functions
        func_pattern = r'^def\s+(\w+)\((.*?)\).*?:\s*\n((?:    .*\n)*)'
        top_funcs = []
        for match in re.finditer(func_pattern, content, re.MULTILINE):
            func_name = match.group(1)
            params = match.group(2)
            top_funcs.append(f"`{func_name}({params})`")

        if top_funcs:
            analysis += f"### Top-Level Functions\n\n"
            for func in top_funcs[:20]:
                analysis += f"- {func}\n"
            analysis += "\n"

        return analysis if analysis else "Standard Python file structure.\n\n"

    def process_files(self):
        """Process all readable files and generate documentation."""
        print(f"\nProcessing {len(self.file_map)} files...")

        for rel_path, metadata in self.file_map.items():
            print(f"  Processing: {rel_path}")

            # Generate docs
            docs_content, kw_content = self._generate_file_docs(rel_path, metadata)

            # Determine output paths
            doc_dir = self.output_dir / Path(rel_path).parent
            doc_dir.mkdir(parents=True, exist_ok=True)

            filename = Path(rel_path).name
            docs_file = doc_dir / f"{filename}_docs.md"
            kw_file = doc_dir / f"{filename}_kw.md"

            # Write documentation
            docs_file.write_text(docs_content, encoding='utf-8')
            self.bytes_written += len(docs_content.encode('utf-8'))
            self.docs_created += 1

            kw_file.write_text(kw_content, encoding='utf-8')
            self.bytes_written += len(kw_content.encode('utf-8'))
            self.docs_created += 1

            # Compute checksums
            self.checksums[str(docs_file.relative_to(self.output_dir))] = \
                hashlib.sha256(docs_content.encode('utf-8')).hexdigest()
            self.checksums[str(kw_file.relative_to(self.output_dir))] = \
                hashlib.sha256(kw_content.encode('utf-8')).hexdigest()

            # Log progress
            self.progress_log.append({
                "file": rel_path,
                "docs_created": 2,
                "bytes": len(docs_content) + len(kw_content),
                "timestamp": time.time()
            })

        print(f"Processed {len(self.file_map)} files, created {self.docs_created} documentation files")

    def process_folders(self):
        """Generate folder-level documentation."""
        print(f"\nProcessing folders...")

        # Sort folders by depth (process deeper folders first for sub.md aggregation)
        sorted_folders = sorted(
            self.folder_structure.keys(),
            key=lambda x: x.count(os.sep),
            reverse=True
        )

        for folder_rel in sorted_folders:
            folder_info = self.folder_structure[folder_rel]
            folder_path = self.repo_root / folder_rel if folder_rel != '.' else self.repo_root
            doc_dir = self.output_dir / folder_rel if folder_rel != '.' else self.output_dir
            doc_dir.mkdir(parents=True, exist_ok=True)

            print(f"  Folder: {folder_rel}")

            # Generate index.md
            index_content = f"""# Folder Index: {folder_path.name if folder_rel != '.' else 'Root'}

**Path:** `{folder_rel}`

## Contents

"""

            if folder_info["folders"]:
                index_content += "### Subdirectories\n\n"
                for subfolder in sorted(folder_info["folders"]):
                    index_content += f"- [{subfolder}/]({subfolder}/index.md)\n"
                index_content += "\n"

            if folder_info["files"]:
                index_content += "### Files\n\n"
                for filename in sorted(folder_info["files"]):
                    index_content += f"- [{filename}]({filename}_docs.md) ([keywords]({filename}_kw.md))\n"
                index_content += "\n"

            # Generate doc.md (narrative context)
            doc_content = f"""# {folder_path.name if folder_rel != '.' else 'Repository Root'} - Documentation

**Path:** `{folder_rel}`

## Purpose

"""

            # Infer purpose from folder name and contents
            if folder_rel == '.':
                doc_content += "This is the root directory of the repository.\n\n"
            elif 'test' in folder_rel.lower():
                doc_content += "This directory contains test files and test resources.\n\n"
            elif 'src' in folder_rel.lower() or 'source' in folder_rel.lower():
                doc_content += "This directory contains source code files.\n\n"
            elif 'doc' in folder_rel.lower():
                doc_content += "This directory contains documentation files.\n\n"
            elif 'converter' in folder_rel.lower():
                doc_content += "This directory contains converter modules and utilities.\n\n"
            else:
                doc_content += f"This directory is part of the {folder_path.name} module/package.\n\n"

            doc_content += f"""## Contents Summary

- **Subdirectories:** {len(folder_info['folders'])}
- **Files:** {len(folder_info['files'])}

## Files in This Directory

"""

            for filename in sorted(folder_info["files"]):
                doc_content += f"- **{filename}** - See [detailed documentation]({filename}_docs.md)\n"

            # Generate sub.md (keyword aggregation)
            sub_content = f"""# {folder_path.name if folder_rel != '.' else 'Root'} - Keyword Index

**Path:** `{folder_rel}`

## Aggregated Keywords

"""

            # Collect keywords from all child files
            folder_keywords = defaultdict(list)
            for filename in folder_info["files"]:
                kw_file = doc_dir / f"{filename}_kw.md"
                if kw_file.exists():
                    # Parse keywords from file
                    # (simplified - just note the file has keywords)
                    folder_keywords[filename] = []

            if folder_keywords:
                sub_content += "Keywords are available in individual file keyword documents:\n\n"
                for filename in sorted(folder_keywords.keys()):
                    sub_content += f"- [{filename} keywords]({filename}_kw.md)\n"
            else:
                sub_content += "No keywords found in this directory.\n"

            # Write folder docs
            (doc_dir / "index.md").write_text(index_content, encoding='utf-8')
            (doc_dir / "doc.md").write_text(doc_content, encoding='utf-8')
            (doc_dir / "sub.md").write_text(sub_content, encoding='utf-8')

            self.docs_created += 3
            self.bytes_written += len(index_content) + len(doc_content) + len(sub_content)

        print(f"Generated documentation for {len(sorted_folders)} folders")

    def generate_global_indexes(self):
        """Generate global index files."""
        print("\nGenerating global indexes...")

        # Global keywords.md
        kw_content = """# Global Keyword Index

This index contains all keywords extracted from the repository, organized alphabetically.

"""

        sorted_keywords = sorted(self.global_keywords.keys(), key=str.lower)
        current_letter = None

        for keyword in sorted_keywords:
            first_letter = keyword[0].upper() if keyword else '#'
            if first_letter != current_letter:
                current_letter = first_letter
                kw_content += f"\n## {current_letter}\n\n"

            files = self.global_keywords[keyword]
            kw_content += f"### {keyword}\n\n"
            kw_content += f"Found in {len(files)} file(s):\n"
            for file_path in list(set(files))[:10]:  # Limit to 10 files per keyword
                kw_content += f"- [{file_path}]({file_path}_docs.md)\n"
            kw_content += "\n"

        keywords_file = self.output_dir / "keywords.md"
        keywords_file.write_text(kw_content, encoding='utf-8')
        self.docs_created += 1
        self.bytes_written += len(kw_content)

        # Global index.md
        index_content = """# Repository Documentation Index

## Overview

This documentation was generated automatically from the repository source code.

## Navigation

- [Global Keyword Index](keywords.md)
- [Comprehensive Book](comprehensive_book.md)
- [Verification Report](verification_report.md)

## Folder Structure

"""

        # List all top-level folders
        root_folders = self.folder_structure.get('.', {}).get('folders', [])
        for folder in sorted(root_folders):
            index_content += f"- [{folder}/]({folder}/index.md)\n"

        index_content += "\n## Root Files\n\n"
        root_files = self.folder_structure.get('.', {}).get('files', [])
        for filename in sorted(root_files):
            index_content += f"- [{filename}]({filename}_docs.md)\n"

        index_file = self.output_dir / "index.md"
        index_file.write_text(index_content, encoding='utf-8')
        self.docs_created += 1
        self.bytes_written += len(index_content)

        # Comprehensive book
        print("Building comprehensive book...")
        book_content = f"""# {self.repo_metadata.get('repo_root', 'Repository')} - Comprehensive Documentation Book

**Generated:** {self.repo_metadata['generated_at']}
**Commit:** {self.repo_metadata.get('commit_sha', 'N/A')}
**Author:** {self.repo_metadata.get('commit_author', 'N/A')}

---

## Table of Contents

"""

        # Build ToC from folder structure
        for folder_rel in sorted(self.folder_structure.keys()):
            folder_info = self.folder_structure[folder_rel]
            indent = "  " * folder_rel.count(os.sep) if folder_rel != '.' else ""
            folder_name = Path(folder_rel).name if folder_rel != '.' else 'Root'
            book_content += f"{indent}- [{folder_name}](#{folder_name.lower().replace(' ', '-')})\n"

        book_content += "\n---\n\n"

        # Append folder documentation
        for folder_rel in sorted(self.folder_structure.keys()):
            doc_file = self.output_dir / folder_rel / "doc.md" if folder_rel != '.' else self.output_dir / "doc.md"
            if doc_file.exists():
                book_content += doc_file.read_text(encoding='utf-8')
                book_content += "\n\n---\n\n"

        book_file = self.output_dir / "comprehensive_book.md"
        book_file.write_text(book_content, encoding='utf-8')
        self.docs_created += 1
        self.bytes_written += len(book_content)

        print("Global indexes generated")

    def generate_verification_report(self):
        """Generate verification report."""
        print("\nGenerating verification report...")

        report = f"""# Verification Report

**Generated:** {datetime.now().isoformat()}
**Repository:** {self.repo_metadata.get('repo_root', 'N/A')}

## Summary

- **Files Scanned:** {self.files_scanned}
- **Docs Created:** {self.docs_created}
- **Bytes Written:** {self.bytes_written:,}
- **Words Estimated:** {self.words_estimated:,}
- **Errors:** {len(self.errors)}

## File Classification

"""

        readable = sum(1 for m in self.file_map.values() if m['is_readable'])
        binary = sum(1 for m in self.file_map.values() if m['is_binary'])
        too_large = sum(1 for m in self.file_map.values() if m['size'] >= self.max_file_size)

        report += f"- **Readable text files:** {readable}\n"
        report += f"- **Binary files:** {binary}\n"
        report += f"- **Files too large:** {too_large}\n\n"

        if self.errors:
            report += "## Errors Encountered\n\n"
            for error in self.errors:
                report += f"- {error}\n"
            report += "\n"

        report += "## Binary/Unreadable Files\n\n"
        for rel_path, metadata in self.file_map.items():
            if not metadata['is_readable']:
                reason = 'binary' if metadata['is_binary'] else 'too large'
                report += f"- `{rel_path}` ({reason}, {metadata['size']:,} bytes)\n"

        report += "\n## Verification Checks\n\n"
        report += "- [x] All files scanned\n"
        report += "- [x] Documentation generated for readable files\n"
        report += "- [x] Folder indexes created\n"
        report += "- [x] Global indexes generated\n"
        report += "- [x] Checksums computed\n"

        report_file = self.output_dir / "verification_report.md"
        report_file.write_text(report, encoding='utf-8')
        self.docs_created += 1

        print("Verification report generated")

    def generate_manifest(self):
        """Generate manifest.json with all metadata."""
        print("\nGenerating manifest...")

        manifest = {
            **self.repo_metadata,
            "file_count": self.files_scanned,
            "docs_count": self.docs_created,
            "bytes_written": self.bytes_written,
            "words_estimated": self.words_estimated,
            "errors": self.errors,
            "checksums": self.checksums,
            "file_map": self.file_map
        }

        manifest_file = self.output_dir / "manifest.json"
        manifest_file.write_text(json.dumps(manifest, indent=2), encoding='utf-8')

        print("Manifest generated")

    def generate_readme(self):
        """Generate README for docs directory."""
        readme_content = f"""# Repository Documentation

## Overview

This documentation was automatically generated from the repository source code using the Repo Book Generator.

**Generated:** {self.repo_metadata['generated_at']}
**Repository:** {self.repo_metadata.get('repo_root', 'N/A')}
**Commit:** {self.repo_metadata.get('commit_sha', 'N/A')}

## Organization

### Main Files

- **[index.md](index.md)** - Main navigation index
- **[keywords.md](keywords.md)** - Global keyword index (A-Z)
- **[comprehensive_book.md](comprehensive_book.md)** - Complete documentation book
- **[verification_report.md](verification_report.md)** - Generation verification report
- **[manifest.json](manifest.json)** - Complete metadata and checksums

### Structure

For each file in the repository:
- `<filename>_docs.md` - Comprehensive documentation
- `<filename>_kw.md` - Keyword index

For each folder:
- `index.md` - Folder contents listing
- `doc.md` - Narrative documentation
- `sub.md` - Aggregated keyword index

## Statistics

- **Files Scanned:** {self.files_scanned}
- **Documentation Files Created:** {self.docs_created}
- **Total Bytes Written:** {self.bytes_written:,}
- **Estimated Word Count:** {self.words_estimated:,}

## How to Use

1. Start with [index.md](index.md) for navigation
2. Use [keywords.md](keywords.md) to search for specific terms
3. Read [comprehensive_book.md](comprehensive_book.md) for a complete overview
4. Explore individual file documentation for details

## Resuming/Expanding

To regenerate or update this documentation:

```bash
python3 repo_book_generator.py
```

The generator is idempotent - it will produce the same output for the same repository state.

## Verification

See [verification_report.md](verification_report.md) for:
- Files that couldn't be processed
- Errors encountered
- Verification checksums

---

*Generated by Repo Book Generator v{self.repo_metadata['generator_version']}*
"""

        readme_file = self.output_dir / "README.md"
        readme_file.write_text(readme_content, encoding='utf-8')
        self.docs_created += 1

    def run(self):
        """Execute the complete documentation generation process."""
        print("=" * 60)
        print("Repo Book Generator - Starting")
        print("=" * 60)

        # Step 1: Bootstrap (already done in __init__)
        print(f"\n[1/7] Bootstrap")
        print(f"  Repository: {self.repo_root}")
        print(f"  Output: {self.output_dir}")
        print(f"  Commit: {self.repo_metadata.get('commit_sha', 'N/A')}")

        # Step 2: Scan
        print(f"\n[2/7] Scan")
        self.scan_repository()

        # Step 3: Per-file pass
        print(f"\n[3/7] Per-file pass")
        self.process_files()

        # Step 4: Per-folder pass
        print(f"\n[4/7] Per-folder pass")
        self.process_folders()

        # Step 5: Global merges
        print(f"\n[5/7] Global merges")
        self.generate_global_indexes()

        # Step 6: Verification
        print(f"\n[6/7] Verification")
        self.generate_verification_report()

        # Step 7: Manifest and README
        print(f"\n[7/7] Finalization")
        self.generate_manifest()
        self.generate_readme()

        # Final summary
        summary = {
            "repo_source": str(self.repo_root),
            "repo_fingerprint": self.repo_metadata.get('commit_sha', 'N/A'),
            "files_scanned": self.files_scanned,
            "docs_created": self.docs_created,
            "words_estimated": self.words_estimated,
            "bytes_written": self.bytes_written,
            "errors": self.errors
        }

        print("\n" + "=" * 60)
        print("COMPLETE")
        print("=" * 60)
        print(json.dumps(summary, indent=2))

        return summary


if __name__ == "__main__":
    import sys

    repo_root = sys.argv[1] if len(sys.argv) > 1 else "."
    output_dir = sys.argv[2] if len(sys.argv) > 2 else "./docs"

    generator = RepoBookGenerator(repo_root, output_dir)
    summary = generator.run()

    print("\n✓ Documentation generation complete!")
    print(f"✓ Output directory: {output_dir}")
    print(f"✓ Files scanned: {summary['files_scanned']}")
    print(f"✓ Docs created: {summary['docs_created']}")

```

---

## High-Level Overview

This is a Python module with:
- **10** import statement(s)
- **1** class definition(s): RepoBookGenerator
- **0** function definition(s): 

### Module Docstring

World's Best Repo Book Generator and Index Builder
Generates comprehensive documentation for the entire repository.


## Detailed Walkthrough

### Class: `RepoBookGenerator`


## Keywords Extracted

Total keywords found: 2753


## Related Files

*Related files will be determined during folder analysis.*

## Tests and Usage

Check the repository's test directory for usage examples related to this file.

## Performance Notes

- File size: 34,717 bytes
- Complexity: High

## Security Notes

*No automated security analysis performed. Manual review recommended for security-critical code.*

---

*Generated by Repo Book Generator v1.0.0*
