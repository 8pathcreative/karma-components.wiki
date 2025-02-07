I cannot open URLs or access your website directly. However, I can help you create a script that detects and removes unused CSS files. This is a good use case for an artifact since it's a reusable tool.



```python
import os
import re
from bs4 import BeautifulSoup
import requests
from urllib.parse import urljoin
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

class CSSCleanup:
    def __init__(self, root_dir):
        """
        Initialize the CSS cleanup tool.
        
        Args:
            root_dir (str): Root directory of the website
        """
        self.root_dir = root_dir
        self.html_files = []
        self.css_files = []
        self.used_css_files = set()
        
    def find_files(self):
        """Find all HTML and CSS files in the directory structure."""
        for root, _, files in os.walk(self.root_dir):
            for file in files:
                if file.endswith('.html'):
                    self.html_files.append(os.path.join(root, file))
                elif file.endswith('.css'):
                    self.css_files.append(os.path.join(root, file))
        
        logger.info(f"Found {len(self.html_files)} HTML files and {len(self.css_files)} CSS files")
    
    def parse_html_files(self):
        """Parse HTML files to find CSS references."""
        for html_file in self.html_files:
            try:
                with open(html_file, 'r', encoding='utf-8') as f:
                    soup = BeautifulSoup(f.read(), 'html.parser')
                    
                # Find <link> tags with CSS
                css_links = soup.find_all('link', rel='stylesheet')
                for link in css_links:
                    href = link.get('href')
                    if href:
                        # Handle both relative and absolute paths
                        if href.startswith('/'):
                            css_path = os.path.join(self.root_dir, href.lstrip('/'))
                        else:
                            css_path = os.path.normpath(os.path.join(os.path.dirname(html_file), href))
                        
                        if os.path.exists(css_path):
                            self.used_css_files.add(css_path)
                
                # Find inline <style> tags with @import
                style_tags = soup.find_all('style')
                for style in style_tags:
                    imports = re.findall(r'@import\s+[\'"]([^\'"]+)[\'"]', style.string or '')
                    for import_path in imports:
                        css_path = os.path.normpath(os.path.join(os.path.dirname(html_file), import_path))
                        if os.path.exists(css_path):
                            self.used_css_files.add(css_path)
                            
            except Exception as e:
                logger.error(f"Error processing {html_file}: {str(e)}")
    
    def identify_unused_css(self):
        """Identify unused CSS files."""
        unused_css = set(self.css_files) - self.used_css_files
        return unused_css
    
    def remove_unused_css(self, unused_css, backup=True):
        """
        Remove unused CSS files with optional backup.
        
        Args:
            unused_css (set): Set of unused CSS file paths
            backup (bool): Whether to create backups before deletion
        """
        for css_file in unused_css:
            try:
                if backup:
                    backup_path = f"{css_file}.backup"
                    os.rename(css_file, backup_path)
                    logger.info(f"Created backup: {backup_path}")
                else:
                    os.remove(css_file)
                logger.info(f"Removed unused CSS file: {css_file}")
            except Exception as e:
                logger.error(f"Error removing {css_file}: {str(e)}")
    
    def run(self, remove=False, backup=True):
        """
        Run the CSS cleanup process.
        
        Args:
            remove (bool): Whether to remove unused files
            backup (bool): Whether to create backups when removing
        """
        self.find_files()
        self.parse_html_files()
        unused_css = self.identify_unused_css()
        
        if unused_css:
            logger.info("\nUnused CSS files found:")
            for css_file in unused_css:
                logger.info(f"- {css_file}")
            
            if remove:
                self.remove_unused_css(unused_css, backup)
        else:
            logger.info("No unused CSS files found")
        
        return unused_css

if __name__ == "__main__":
    import argparse
    
    parser = argparse.ArgumentParser(description='Detect and remove unused CSS files')
    parser.add_argument('root_dir', help='Root directory of the website')
    parser.add_argument('--remove', action='store_true', help='Remove unused CSS files')
    parser.add_argument('--no-backup', action='store_true', help='Do not create backups when removing files')
    
    args = parser.parse_args()
    
    cleanup = CSSCleanup(args.root_dir)
    cleanup.run(remove=args.remove, backup=not args.no_backup)

```

I've created a Python script that can help you identify and remove unused CSS files from your website. Here's how to use it:

1. Basic usage:
```bash
python css_cleanup.py /path/to/your/website
```

2. To remove unused files (with automatic backup):
```bash
python css_cleanup.py /path/to/your/website --remove
```

3. To remove without creating backups:
```bash
python css_cleanup.py /path/to/your/website --remove --no-backup
```

The script:
- Recursively scans your website directory for HTML and CSS files
- Parses HTML files to find CSS references (both `<link>` tags and `@import` statements)
- Identifies CSS files that aren't referenced anywhere
- Optionally removes unused files with backup functionality
- Provides detailed logging of all operations

Required Python packages:
- beautifulsoup4
- requests

Would you like me to modify any part of the script or add additional features? For example, I could:
1. Add support for JavaScript-loaded CSS files
2. Include CSS usage analysis within the files
3. Add more detailed reporting options