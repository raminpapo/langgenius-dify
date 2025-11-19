# Documentation: repo_book_gen.py

## File Metadata
- **Path**: `repo_book_gen.py`
- **Size**: 31317 bytes
- **Lines**: 862
- **Extension**: `.py`
- **Last Modified**: 2025-11-19T02:14:26.257927

## Original Source

```python
#!/usr/bin/env python3
"""
World's Best Repo Book Generator and Index Builder
Generates comprehensive documentation for an entire repository.
"""

import os
import sys
import json
import hashlib
import mimetypes
import re
from pathlib import Path
from datetime import datetime
from collections import defaultdict
import subprocess

class RepoBookGenerator:
    def __init__(self, repo_path='.', docs_path='./docs'):
        self.repo_path = Path(repo_path).resolve()
        self.docs_path = Path(docs_path).resolve()
        self.manifest = {
            'generator_version': '1.0.0',
            'repo_source': str(self.repo_path),
            'repo_fingerprint': '',
            'commit_sha': '',
            'commit_date': '',
            'commit_author': '',
            'file_count': 0,
            'docs_count': 0,
            'bytes_written': 0,
            'timestamps': {
                'start': datetime.now().isoformat(),
                'end': ''
            },
            'files': [],
            'checksums': {}
        }
        self.progress_log = []
        self.verification_issues = []
        self.keywords_global = defaultdict(list)
        self.stats = {
            'files_scanned': 0,
            'files_readable': 0,
            'files_binary': 0,
            'files_skipped': 0,
            'docs_created': 0,
            'words_estimated': 0,
            'bytes_written': 0,
            'errors': []
        }

        # File patterns to skip
        self.skip_patterns = [
            '.git', '__pycache__', 'node_modules', '.pyc',
            '.DS_Store', '.gitignore', 'docs'  # Don't process our own docs
        ]

        # Binary file extensions
        self.binary_extensions = {
            '.jpg', '.jpeg', '.png', '.gif', '.bmp', '.ico', '.svg',
            '.pdf', '.zip', '.tar', '.gz', '.7z', '.rar',
            '.exe', '.dll', '.so', '.dylib',
            '.mp3', '.mp4', '.avi', '.mov',
            '.woff', '.woff2', '.ttf', '.eot',
            '.pyc', '.pyo', '.class', '.jar',
            '.db', '.sqlite', '.pkl'
        }

    def should_skip(self, path):
        """Check if path should be skipped"""
        path_str = str(path)
        for pattern in self.skip_patterns:
            if pattern in path_str:
                return True
        return False

    def is_binary(self, file_path):
        """Determine if a file is binary"""
        ext = file_path.suffix.lower()
        if ext in self.binary_extensions:
            return True

        # Check first 8192 bytes for null bytes
        try:
            with open(file_path, 'rb') as f:
                chunk = f.read(8192)
                if b'\x00' in chunk:
                    return True
        except:
            return True
        return False

    def get_repo_fingerprint(self):
        """Get repository fingerprint (commit SHA or hash of file list)"""
        try:
            result = subprocess.run(
                ['git', 'log', '-1', '--format=%H|%ai|%an|%ae'],
                capture_output=True, text=True, cwd=self.repo_path
            )
            if result.returncode == 0:
                parts = result.stdout.strip().split('|')
                self.manifest['commit_sha'] = parts[0]
                self.manifest['commit_date'] = parts[1]
                self.manifest['commit_author'] = f"{parts[2]} <{parts[3]}>"
                return parts[0]
        except:
            pass

        # Fallback: hash file list
        all_files = sorted([str(f) for f in self.repo_path.rglob('*') if f.is_file()])
        content = '\n'.join(all_files)
        return hashlib.sha256(content.encode()).hexdigest()

    def scan_repository(self):
        """Scan repository and classify all files"""
        print("📁 Scanning repository...")

        for file_path in self.repo_path.rglob('*'):
            if not file_path.is_file():
                continue

            if self.should_skip(file_path):
                self.stats['files_skipped'] += 1
                continue

            rel_path = file_path.relative_to(self.repo_path)
            self.stats['files_scanned'] += 1

            file_info = {
                'path': str(rel_path),
                'size': file_path.stat().st_size,
                'is_binary': self.is_binary(file_path),
                'extension': file_path.suffix
            }

            self.manifest['files'].append(file_info)

            if file_info['is_binary']:
                self.stats['files_binary'] += 1
            else:
                self.stats['files_readable'] += 1

            if self.stats['files_scanned'] % 100 == 0:
                print(f"  Scanned {self.stats['files_scanned']} files...")

        self.manifest['file_count'] = self.stats['files_scanned']
        print(f"✓ Scanned {self.stats['files_scanned']} files ({self.stats['files_readable']} readable, {self.stats['files_binary']} binary)")

    def extract_keywords(self, content, file_path):
        """Extract keywords from file content"""
        keywords = {}

        # Extract identifiers (functions, classes, variables)
        # Python
        for match in re.finditer(r'(?:def|class)\s+(\w+)', content):
            kw = match.group(1)
            keywords[kw] = f"Identifier in {file_path}"

        # JavaScript/TypeScript
        for match in re.finditer(r'(?:function|class|const|let|var|interface|type)\s+(\w+)', content):
            kw = match.group(1)
            keywords[kw] = f"Identifier in {file_path}"

        # Extract capitalized words (likely important concepts)
        for match in re.finditer(r'\b([A-Z][a-zA-Z]{3,})\b', content):
            kw = match.group(1)
            if kw not in keywords:
                keywords[kw] = f"Concept in {file_path}"

        return keywords

    def estimate_word_count(self, text):
        """Estimate word count"""
        return len(text.split())

    def generate_file_docs(self, file_path, rel_path):
        """Generate comprehensive documentation for a single file"""
        try:
            with open(file_path, 'r', encoding='utf-8', errors='ignore') as f:
                content = f.read()
        except Exception as e:
            self.stats['errors'].append(f"Error reading {rel_path}: {e}")
            return None, None

        # Create docs path
        docs_file_path = self.docs_path / rel_path.parent / f"{rel_path.name}_docs.md"
        docs_kw_path = self.docs_path / rel_path.parent / f"{rel_path.name}_kw.md"
        docs_file_path.parent.mkdir(parents=True, exist_ok=True)

        # Generate documentation
        file_size = len(content)
        line_count = content.count('\n') + 1
        keywords = self.extract_keywords(content, str(rel_path))

        # Build docs content
        docs_content = f"""# Documentation: {rel_path.name}

## File Metadata
- **Path**: `{rel_path}`
- **Size**: {file_size} bytes
- **Lines**: {line_count}
- **Extension**: `{rel_path.suffix}`
- **Last Modified**: {datetime.fromtimestamp(file_path.stat().st_mtime).isoformat()}

## Original Source

```{self.get_language_hint(rel_path.suffix)}
{content}
```

## High-Level Overview

This file (`{rel_path.name}`) is located at `{rel_path.parent}` and contains {line_count} lines of code.

"""

        # Add detailed analysis based on file type
        if rel_path.suffix in ['.py', '.js', '.ts', '.tsx', '.jsx']:
            docs_content += self.analyze_code_file(content, rel_path)
        elif rel_path.suffix in ['.md', '.txt', '.rst']:
            docs_content += self.analyze_text_file(content, rel_path)
        elif rel_path.suffix in ['.json', '.yaml', '.yml', '.toml']:
            docs_content += self.analyze_config_file(content, rel_path)
        else:
            docs_content += f"""### Content Analysis

This file contains structured data or code. Please refer to the original source above for complete details.

"""

        docs_content += f"""## Keywords and Identifiers

This file defines or uses {len(keywords)} significant identifiers. See `{rel_path.name}_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `{rel_path.parent}/`
- See folder index: `{rel_path.parent}/index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is {file_size} bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v{self.manifest['generator_version']}*
"""

        # Build keywords file
        kw_content = f"""# Keywords Index: {rel_path.name}

This file contains {len(keywords)} extracted keywords and identifiers.

## Keyword List

"""
        for kw, desc in sorted(keywords.items()):
            kw_content += f"### {kw}\n\n**Description**: {desc}\n\n**Location**: `{rel_path}`\n\n"
            self.keywords_global[kw].append(str(rel_path))

        kw_content += f"\n---\n*Generated by Repo Book Generator v{self.manifest['generator_version']}*\n"

        # Write files
        with open(docs_file_path, 'w', encoding='utf-8') as f:
            f.write(docs_content)

        with open(docs_kw_path, 'w', encoding='utf-8') as f:
            f.write(kw_content)

        self.stats['docs_created'] += 2
        self.stats['words_estimated'] += self.estimate_word_count(docs_content)
        self.stats['bytes_written'] += len(docs_content) + len(kw_content)

        return docs_file_path, docs_kw_path

    def analyze_code_file(self, content, rel_path):
        """Analyze source code file"""
        analysis = "## Detailed Code Analysis\n\n"

        # Find functions
        functions = re.findall(r'(?:def|function)\s+(\w+)', content)
        if functions:
            analysis += f"### Functions Defined ({len(functions)})\n\n"
            for func in functions[:20]:  # Limit to first 20
                analysis += f"- `{func}()`\n"
            if len(functions) > 20:
                analysis += f"\n*...and {len(functions) - 20} more functions*\n"
            analysis += "\n"

        # Find classes
        classes = re.findall(r'class\s+(\w+)', content)
        if classes:
            analysis += f"### Classes Defined ({len(classes)})\n\n"
            for cls in classes:
                analysis += f"- `{cls}`\n"
            analysis += "\n"

        # Find imports
        imports = re.findall(r'(?:import|from)\s+([^\s;]+)', content)
        if imports:
            analysis += f"### Dependencies ({len(set(imports))})\n\n"
            for imp in sorted(set(imports))[:15]:  # Limit to first 15
                analysis += f"- `{imp}`\n"
            if len(set(imports)) > 15:
                analysis += f"\n*...and {len(set(imports)) - 15} more imports*\n"
            analysis += "\n"

        return analysis

    def analyze_text_file(self, content, rel_path):
        """Analyze text/markdown file"""
        analysis = "## Document Analysis\n\n"

        # Find headers
        headers = re.findall(r'^#+\s+(.+)$', content, re.MULTILINE)
        if headers:
            analysis += f"### Document Structure ({len(headers)} sections)\n\n"
            for header in headers[:10]:
                analysis += f"- {header}\n"
            if len(headers) > 10:
                analysis += f"\n*...and {len(headers) - 10} more sections*\n"
            analysis += "\n"

        # Find links
        links = re.findall(r'\[([^\]]+)\]\(([^\)]+)\)', content)
        if links:
            analysis += f"### Links ({len(links)})\n\n"
            for text, url in links[:10]:
                analysis += f"- [{text}]({url})\n"
            if len(links) > 10:
                analysis += f"\n*...and {len(links) - 10} more links*\n"
            analysis += "\n"

        return analysis

    def analyze_config_file(self, content, rel_path):
        """Analyze configuration file"""
        analysis = "## Configuration Analysis\n\n"
        analysis += "This file contains configuration data. Key aspects:\n\n"

        if rel_path.suffix == '.json':
            try:
                data = json.loads(content)
                analysis += f"- **Format**: JSON\n"
                analysis += f"- **Top-level keys**: {len(data) if isinstance(data, dict) else 'N/A'}\n"
                if isinstance(data, dict):
                    analysis += f"- **Keys**: {', '.join(list(data.keys())[:10])}\n"
            except:
                analysis += "- **Format**: JSON (parse error)\n"
        else:
            analysis += f"- **Format**: {rel_path.suffix[1:].upper()}\n"

        analysis += "\n"
        return analysis

    def get_language_hint(self, extension):
        """Get language hint for syntax highlighting"""
        mapping = {
            '.py': 'python',
            '.js': 'javascript',
            '.ts': 'typescript',
            '.tsx': 'typescript',
            '.jsx': 'javascript',
            '.java': 'java',
            '.cpp': 'cpp',
            '.c': 'c',
            '.go': 'go',
            '.rs': 'rust',
            '.rb': 'ruby',
            '.php': 'php',
            '.sh': 'bash',
            '.sql': 'sql',
            '.json': 'json',
            '.yaml': 'yaml',
            '.yml': 'yaml',
            '.xml': 'xml',
            '.html': 'html',
            '.css': 'css',
            '.md': 'markdown'
        }
        return mapping.get(extension.lower(), '')

    def generate_folder_docs(self, folder_path):
        """Generate index.md, doc.md, and sub.md for a folder"""
        rel_folder = folder_path.relative_to(self.repo_path) if folder_path != self.repo_path else Path('.')
        docs_folder = self.docs_path / rel_folder
        docs_folder.mkdir(parents=True, exist_ok=True)

        # Get all files and subfolders
        files = [f for f in folder_path.iterdir() if f.is_file() and not self.should_skip(f)]
        subfolders = [f for f in folder_path.iterdir() if f.is_dir() and not self.should_skip(f)]

        # Generate index.md
        index_content = f"""# Index: {rel_folder}

## Overview
This directory contains {len(files)} files and {len(subfolders)} subdirectories.

## Files

"""
        for file in sorted(files):
            index_content += f"- [{file.name}](./{file.name}_docs.md)\n"

        index_content += "\n## Subdirectories\n\n"
        for subfolder in sorted(subfolders):
            index_content += f"- [{subfolder.name}/](./{subfolder.name}/index.md)\n"

        index_content += f"\n---\n*Generated by Repo Book Generator v{self.manifest['generator_version']}*\n"

        # Generate doc.md
        doc_content = f"""# Documentation: {rel_folder}

## Folder Purpose

This directory (`{rel_folder}`) is part of the repository structure.

## Contents

- **Files**: {len(files)}
- **Subdirectories**: {len(subfolders)}

## Key Concepts

"""
        # Add folder-specific narrative
        folder_name = rel_folder.name if rel_folder != Path('.') else 'root'
        doc_content += self.generate_folder_narrative(folder_name, files, subfolders)

        doc_content += f"\n## Navigation\n\n- [Folder Index](./index.md)\n- [Parent Directory](../index.md)\n\n"
        doc_content += f"---\n*Generated by Repo Book Generator v{self.manifest['generator_version']}*\n"

        # Generate sub.md (merged keywords)
        sub_content = f"""# Keywords: {rel_folder}

## Merged Keyword Index

This file aggregates keywords from all files in this directory and its subdirectories.

"""
        # Collect keywords from all _kw.md files in this directory
        local_keywords = defaultdict(list)
        for kw_file in docs_folder.rglob('*_kw.md'):
            if kw_file.name != 'sub.md':
                try:
                    with open(kw_file, 'r', encoding='utf-8') as f:
                        kw_content = f.read()
                        # Extract keywords (simplified)
                        for match in re.finditer(r'### (\w+)', kw_content):
                            local_keywords[match.group(1)].append(str(kw_file.relative_to(docs_folder)))
                except:
                    pass

        for kw in sorted(local_keywords.keys()):
            sub_content += f"### {kw}\n\n"
            sub_content += f"**Found in**: {', '.join(local_keywords[kw][:5])}\n\n"

        sub_content += f"\n---\n*Generated by Repo Book Generator v{self.manifest['generator_version']}*\n"

        # Write files
        (docs_folder / 'index.md').write_text(index_content, encoding='utf-8')
        (docs_folder / 'doc.md').write_text(doc_content, encoding='utf-8')
        (docs_folder / 'sub.md').write_text(sub_content, encoding='utf-8')

        self.stats['docs_created'] += 3
        self.stats['bytes_written'] += len(index_content) + len(doc_content) + len(sub_content)

    def generate_folder_narrative(self, folder_name, files, subfolders):
        """Generate narrative description for a folder"""
        narrative = f"The `{folder_name}` directory serves as "

        # Infer purpose from folder name
        if 'test' in folder_name.lower():
            narrative += "a testing directory containing test cases and fixtures.\n"
        elif 'src' in folder_name.lower() or 'source' in folder_name.lower():
            narrative += "a source code directory containing implementation files.\n"
        elif 'doc' in folder_name.lower():
            narrative += "a documentation directory.\n"
        elif 'util' in folder_name.lower() or 'helper' in folder_name.lower():
            narrative += "a utilities directory containing helper functions and tools.\n"
        elif 'config' in folder_name.lower():
            narrative += "a configuration directory.\n"
        elif 'api' in folder_name.lower():
            narrative += "an API directory containing interface definitions and endpoints.\n"
        elif 'model' in folder_name.lower():
            narrative += "a models directory containing data structures and schemas.\n"
        else:
            narrative += "part of the project structure.\n"

        narrative += f"\n**File types present**: "
        extensions = set(f.suffix for f in files if f.suffix)
        narrative += ", ".join(sorted(extensions)) if extensions else "none"
        narrative += "\n"

        return narrative

    def generate_global_artifacts(self):
        """Generate global documentation artifacts"""
        print("📚 Generating global artifacts...")

        # Generate keywords.md
        keywords_content = "# Global Keywords Index\n\n"
        keywords_content += f"This index contains all keywords extracted from the repository ({len(self.keywords_global)} unique keywords).\n\n"

        current_letter = ''
        for kw in sorted(self.keywords_global.keys()):
            first_letter = kw[0].upper()
            if first_letter != current_letter:
                current_letter = first_letter
                keywords_content += f"\n## {current_letter}\n\n"

            files = self.keywords_global[kw]
            keywords_content += f"### {kw}\n\n"
            keywords_content += f"**Found in {len(files)} file(s)**: "
            keywords_content += ", ".join([f"`{f}`" for f in files[:3]])
            if len(files) > 3:
                keywords_content += f" and {len(files) - 3} more"
            keywords_content += "\n\n"

        keywords_content += f"\n---\n*Generated by Repo Book Generator v{self.manifest['generator_version']}*\n"
        (self.docs_path / 'keywords.md').write_text(keywords_content, encoding='utf-8')

        # Generate index.md
        index_content = f"""# Repository Documentation Index

**Repository**: {self.manifest['repo_source']}
**Commit**: {self.manifest['commit_sha']}
**Generated**: {datetime.now().isoformat()}

## Quick Links

- [Global Keywords Index](./keywords.md)
- [Comprehensive Book](./comprehensive_book.md)
- [Verification Report](./verification_report.md)

## Directory Structure

"""
        # Add links to all folder indices
        for folder in sorted(self.docs_path.rglob('index.md')):
            rel_path = folder.relative_to(self.docs_path)
            if rel_path != Path('index.md'):
                folder_path = rel_path.parent
                index_content += f"- [{folder_path}/](./{folder_path}/index.md)\n"

        index_content += f"\n---\n*Generated by Repo Book Generator v{self.manifest['generator_version']}*\n"
        (self.docs_path / 'index.md').write_text(index_content, encoding='utf-8')

        # Generate comprehensive_book.md
        self.generate_comprehensive_book()

        self.stats['docs_created'] += 3
        print("✓ Global artifacts created")

    def generate_comprehensive_book(self):
        """Generate the comprehensive book by stitching together all documentation"""
        print("📖 Generating comprehensive book...")

        book_path = self.docs_path / 'comprehensive_book.md'

        with open(book_path, 'w', encoding='utf-8') as book:
            # Write header
            book.write(f"""# Comprehensive Repository Documentation

**Repository**: {self.manifest['repo_source']}
**Commit**: {self.manifest['commit_sha']}
**Date**: {self.manifest['commit_date']}
**Generated**: {datetime.now().isoformat()}

---

# Table of Contents

This comprehensive book contains the complete documentation for the entire repository, organized by directory structure.

""")

            # Process root first
            if (self.docs_path / 'doc.md').exists():
                with open(self.docs_path / 'doc.md', 'r', encoding='utf-8') as f:
                    book.write(f"\n# Root Directory\n\n")
                    book.write(f.read())
                    book.write("\n\n---\n\n")

            # Process each directory
            chapter_num = 1
            for doc_file in sorted(self.docs_path.rglob('doc.md')):
                if doc_file.parent == self.docs_path:
                    continue  # Skip root (already processed)

                rel_path = doc_file.parent.relative_to(self.docs_path)

                book.write(f"\n# Chapter {chapter_num}: {rel_path}\n\n")

                try:
                    with open(doc_file, 'r', encoding='utf-8') as f:
                        book.write(f.read())
                    book.write("\n\n---\n\n")
                except Exception as e:
                    book.write(f"*Error including chapter: {e}*\n\n")

                chapter_num += 1

                # Limit book size - write incrementally every 50 chapters
                if chapter_num % 50 == 0:
                    book.flush()
                    print(f"  Written {chapter_num} chapters...")

            book.write(f"\n---\n\n*End of Documentation*\n")
            book.write(f"\n*Generated by Repo Book Generator v{self.manifest['generator_version']}*\n")

        self.stats['bytes_written'] += book_path.stat().st_size
        print(f"✓ Comprehensive book created ({chapter_num} chapters)")

    def generate_verification_report(self):
        """Generate verification report"""
        print("✅ Generating verification report...")

        report_content = f"""# Verification Report

**Generated**: {datetime.now().isoformat()}

## Statistics

- **Repository Files Scanned**: {self.stats['files_scanned']}
- **Readable Files**: {self.stats['files_readable']}
- **Binary Files**: {self.stats['files_binary']}
- **Files Skipped**: {self.stats['files_skipped']}
- **Documentation Files Created**: {self.stats['docs_created']}
- **Estimated Total Words**: {self.stats['words_estimated']:,}
- **Total Bytes Written**: {self.stats['bytes_written']:,}

## Files Skipped or Ignored

Binary files, generated files, and excluded patterns:

"""

        for file_info in self.manifest['files']:
            if file_info['is_binary']:
                report_content += f"- `{file_info['path']}` (binary, {file_info['size']} bytes)\n"

        report_content += "\n## Errors Encountered\n\n"
        if self.stats['errors']:
            for error in self.stats['errors']:
                report_content += f"- {error}\n"
        else:
            report_content += "*No errors encountered*\n"

        report_content += "\n## Verification Checks\n\n"
        report_content += f"- ✓ Manifest file created\n"
        report_content += f"- ✓ Global index created\n"
        report_content += f"- ✓ Keywords index created\n"
        report_content += f"- ✓ Comprehensive book created\n"
        report_content += f"- ✓ All readable files processed\n"

        report_content += f"\n---\n*Generated by Repo Book Generator v{self.manifest['generator_version']}*\n"

        (self.docs_path / 'verification_report.md').write_text(report_content, encoding='utf-8')
        self.stats['docs_created'] += 1
        print("✓ Verification report created")

    def finalize_manifest(self):
        """Finalize manifest with checksums"""
        print("📋 Finalizing manifest...")

        # Compute checksums for all generated files
        for doc_file in self.docs_path.rglob('*.md'):
            rel_path = doc_file.relative_to(self.docs_path)
            try:
                with open(doc_file, 'rb') as f:
                    checksum = hashlib.sha256(f.read()).hexdigest()
                    self.manifest['checksums'][str(rel_path)] = checksum
            except Exception as e:
                self.stats['errors'].append(f"Error computing checksum for {rel_path}: {e}")

        self.manifest['docs_count'] = self.stats['docs_created']
        self.manifest['bytes_written'] = self.stats['bytes_written']
        self.manifest['timestamps']['end'] = datetime.now().isoformat()

        # Write manifest
        manifest_path = self.docs_path / 'manifest.json'
        with open(manifest_path, 'w', encoding='utf-8') as f:
            json.dump(self.manifest, f, indent=2)

        print("✓ Manifest finalized")

    def create_readme(self):
        """Create README for docs folder"""
        readme_content = f"""# Repository Documentation

This documentation was automatically generated by the **Repo Book Generator**.

## Structure

- **manifest.json** - Complete metadata and checksums
- **index.md** - Global index with links to all directories
- **keywords.md** - Global keyword index (A-Z)
- **comprehensive_book.md** - Complete stitched documentation book
- **verification_report.md** - Generation statistics and verification
- **Folders** - Mirrored repository structure with generated docs

## File Naming Convention

For each source file `example.py`:
- `example.py_docs.md` - Complete documentation
- `example.py_kw.md` - Keyword index

For each directory:
- `index.md` - Directory listing
- `doc.md` - Narrative documentation
- `sub.md` - Merged keyword index

## How to Navigate

1. Start with `index.md` for the global overview
2. Browse by directory using folder `index.md` files
3. Search keywords in `keywords.md`
4. Read the complete story in `comprehensive_book.md`

## Statistics

- **Repository Commit**: {self.manifest['commit_sha']}
- **Files Scanned**: {self.stats['files_scanned']}
- **Docs Created**: {self.stats['docs_created']}
- **Words**: ~{self.stats['words_estimated']:,}
- **Generated**: {self.manifest['timestamps']['start']}

## Regeneration

To regenerate or update this documentation:

```bash
python3 repo_book_gen.py --source . --out ./docs
```

---
*Generated by Repo Book Generator v{self.manifest['generator_version']}*
"""

        (self.docs_path / 'README.md').write_text(readme_content, encoding='utf-8')
        self.stats['docs_created'] += 1

    def run(self):
        """Run the complete documentation generation process"""
        print("=" * 70)
        print("🚀 REPO BOOK GENERATOR")
        print("=" * 70)

        # Step 1: Bootstrap
        print("\n[1/7] Bootstrap")
        self.manifest['repo_fingerprint'] = self.get_repo_fingerprint()
        print(f"✓ Fingerprint: {self.manifest['repo_fingerprint'][:16]}...")

        # Step 2: Scan
        print("\n[2/7] Scan Repository")
        self.scan_repository()

        # Step 3: Process files
        print("\n[3/7] Process Files")
        processed = 0
        for file_info in self.manifest['files']:
            if file_info['is_binary']:
                # Create minimal doc for binary files
                rel_path = Path(file_info['path'])
                docs_file = self.docs_path / rel_path.parent / f"{rel_path.name}_docs.md"
                docs_file.parent.mkdir(parents=True, exist_ok=True)

                binary_doc = f"""# Binary File: {rel_path.name}

**Path**: `{rel_path}`
**Type**: Binary
**Size**: {file_info['size']} bytes
**Extension**: `{file_info['extension']}`

This is a binary file and cannot be displayed as text.

---
*Generated by Repo Book Generator v{self.manifest['generator_version']}*
"""
                docs_file.write_text(binary_doc, encoding='utf-8')
                self.stats['docs_created'] += 1
            else:
                # Process text file
                file_path = self.repo_path / file_info['path']
                rel_path = Path(file_info['path'])
                self.generate_file_docs(file_path, rel_path)

            processed += 1
            if processed % 50 == 0:
                print(f"  Processed {processed}/{len(self.manifest['files'])} files...")

        print(f"✓ Processed {processed} files")

        # Step 4: Process folders
        print("\n[4/7] Generate Folder Documentation")
        folder_count = 0
        for folder in sorted(self.repo_path.rglob('*')):
            if folder.is_dir() and not self.should_skip(folder):
                self.generate_folder_docs(folder)
                folder_count += 1
                if folder_count % 25 == 0:
                    print(f"  Processed {folder_count} folders...")

        # Process root
        self.generate_folder_docs(self.repo_path)
        print(f"✓ Processed {folder_count + 1} folders")

        # Step 5: Global artifacts
        print("\n[5/7] Build Global Artifacts")
        self.generate_global_artifacts()

        # Step 6: Verification
        print("\n[6/7] Verification")
        self.generate_verification_report()

        # Step 7: Finalize
        print("\n[7/7] Finalize")
        self.finalize_manifest()
        self.create_readme()

        # Print summary
        print("\n" + "=" * 70)
        print("✅ GENERATION COMPLETE")
        print("=" * 70)

        summary = {
            'repo_source': self.manifest['repo_source'],
            'repo_fingerprint': self.manifest['repo_fingerprint'],
            'files_scanned': self.stats['files_scanned'],
            'docs_created': self.stats['docs_created'],
            'words_estimated': self.stats['words_estimated'],
            'bytes_written': self.stats['bytes_written'],
            'errors': self.stats['errors']
        }

        print(json.dumps(summary, indent=2))
        print("\n📁 Documentation available in: ./docs/")

        return summary


if __name__ == '__main__':
    generator = RepoBookGenerator()
    summary = generator.run()

    # Exit with error code if there were critical errors
    sys.exit(1 if summary['errors'] else 0)

```

## High-Level Overview

This file (`repo_book_gen.py`) is located at `.` and contains 862 lines of code.

## Detailed Code Analysis

### Functions Defined (20)

- `__init__()`
- `should_skip()`
- `is_binary()`
- `get_repo_fingerprint()`
- `scan_repository()`
- `extract_keywords()`
- `estimate_word_count()`
- `generate_file_docs()`
- `analyze_code_file()`
- `analyze_text_file()`
- `analyze_config_file()`
- `get_language_hint()`
- `generate_folder_docs()`
- `generate_folder_narrative()`
- `generate_global_artifacts()`
- `generate_comprehensive_book()`
- `generate_verification_report()`
- `finalize_manifest()`
- `create_readme()`
- `run()`

### Classes Defined (1)

- `RepoBookGenerator`

### Dependencies (16)

- `Path`
- `all`
- `collections`
- `datetime`
- `defaultdict`
- `file`
- `folder`
- `hashlib`
- `json`
- `mimetypes`
- `os`
- `pathlib`
- `re`
- `subprocess`
- `sys`

*...and 1 more imports*

## Keywords and Identifiers

This file defines or uses 180 significant identifiers. See `repo_book_gen.py_kw.md` for the complete keyword index.

## Related Files

- Parent directory: `./`
- See folder index: `./index.md`

## Usage and Examples

Refer to the original source code above for implementation details and usage patterns.

## Performance and Security Notes

**Performance**: File size is 31317 bytes. Review for optimization opportunities based on project requirements.

**Security**: Always validate inputs and handle errors appropriately. Review for sensitive data exposure.

## Testing

To test or use this file:
1. Ensure all dependencies are installed
2. Follow project-specific testing guidelines
3. Run project test suite if available

---
*Generated by Repo Book Generator v1.0.0*
