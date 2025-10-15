# Flask Blog with Jinja Templates

A simple blog application built with Flask that demonstrates URL building and Jinja templating. This project shows how to create dynamic web pages using templates instead of creating separate HTML files for each blog post.

## Features

- **Dynamic Content**: Same template structure renders different blog posts
- **Jinja Templating**: Template inheritance, blocks, loops, and variables
- **URL Building**: Dynamic routes and URL generation with `url_for()`
- **Responsive Design**: Clean, modern styling that works on all devices
- **Blog Functionality**: Homepage with post previews and detailed post pages

## Project Structure

```
flask-blog/
├── app.py              # Main Flask application
├── requirements.txt    # Python dependencies
├── README.md          # This file
└── templates/
    ├── base.html      # Base template with common layout
    ├── index.html     # Homepage showing all blog posts
    └── post.html      # Individual post detail page
```

## Installation & Setup

1. **Clone or download the project files**

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**:
   ```bash
   python app.py
   ```

4. **Open your browser** and navigate to:
   ```
   http://127.0.0.1:5000
   ```

## How It Works

### Jinja Templating Features Demonstrated

- **Template Inheritance**: `base.html` provides the common layout that other templates extend
- **Blocks**: `{% block content %}` and `{% block title %}` allow child templates to override specific sections
- **Variables**: `{{ post.title }}`, `{{ post.author }}` render dynamic content
- **Loops**: `{% for post in posts %}` iterates through blog posts
- **Filters**: `{{ post.content[:150] }}` shows content preview
- **URL Generation**: `{{ url_for('index') }}` creates links between pages

### URL Building

- **Static Route**: `/` displays the homepage with all blog posts
- **Dynamic Route**: `/post/<int:post_id>` shows individual blog posts
- **URL Generation**: Uses Flask's `url_for()` function to build URLs dynamically

## Adding New Blog Posts

To add a new blog post, simply add a new dictionary to the `blog_posts` list in `app.py`:

```python
{
    'id': 4,
    'title': 'Your New Post Title',
    'subtitle': 'Your subtitle here',
    'author': 'Your Name',
    'date': 'March 30, 2024',
    'content': '''
    Your blog post content goes here...
    '''
}
```

The new post will automatically appear on the homepage and be accessible via its own URL.

## Key Learning Points

1. **Template Reusability**: One template can render multiple different pages
2. **Separation of Concerns**: Data (Python) is separate from presentation (HTML/Jinja)
3. **Dynamic URLs**: Routes can accept parameters to show different content
4. **URL Building**: `url_for()` creates maintainable links between pages
5. **Template Inheritance**: Reduces code duplication and maintains consistency

## Next Steps

- Add a database to store blog posts persistently
- Implement user authentication and post creation
- Add categories and tags for blog posts
- Include pagination for large numbers of posts
- Add a search functionality

## Technologies Used

- **Flask**: Python web framework
- **Jinja2**: Template engine (included with Flask)
- **HTML/CSS**: Frontend styling and structure