- Line 1,2,7:
  - Defines the HTML structure with <html>, <head>, and <body>.
  - Sets the character encoding (UTF-8) for universal text compatibility.
  - Enables responsive design with meta viewport.
  - The `<title>` tag sets the page title.
- Line 9: Checks if the user is authenticated (logged in). If authenticated, shows the logout button and post management features.
- Line 10: Displays a message confirming login.
- Line 11-14: 
  - Creates a logout button.
  - Uses `@csrf` to prevent Cross-Site Request Forgery (CSRF) attacks.
  - Method is `POST` because Laravel requires POST requests for actions like logout.
- Line 15-23:
  - Displays a form to create a new post.
  - `@csrf` token is required for form security.
  - The input fields accept:
    - `title` (Post title)
    - `body` (Post content)
  - The form submits data via `POST` to `/create-post`.
- Line 26: Loops through all posts using `@foreach($posts as $post)`.
- Line 27: Each post is displayed inside a gray box.
- Line 28: Displays the post title and author’s name.
- Line 29: Renders post content.
- Line 30: Links to the post editing page.
- Line 31-35:
  - Submits a DELETE request to `/delete-post/{post_id}`.
  - Uses `@csrf` for security.
  - `@method('DELETE')` spoofs a DELETE request (since HTML forms only support GET/POST).
- Line 39: If the user is not logged in, show registration and login forms.
- Line 40-49:
  - Allows new users to register.
  - Fields:
    - `name`
    - `email`
    - `password`
  - Submits data to `/register` via POST request
- Line 50-58:
  - Allows users to log in.
  - Fields:
    - `loginname` (Username)
    - `loginpassword` (Password)
  - Submits data to /login via POST request.
- Line 59: Closes the `@auth` directive.

```html
1 <html lang="en">
2 <head>
3    <meta charset="UTF-8">
4    <meta name="viewport" content="width=device-width, initial-scale=1.0">
5    <title>Document</title>
6 </head>
7 <body>
8
9    @auth
10        <p>Congrats you are logged in</p>
11        <form action="/logout" method="POST">
12            @csrf
13            <button>Logout</button>
14        </form>
15        <div style="border: 3px solid black;">
16            <h2>Create a New Post</h2>
17            <form action="/create-post" method="POST" style="display: flex">
18              @csrf
19              <input type="text" name="title" placeholder="post title">
20              <textarea name="body" placeholder="body content..."></textarea>
21              <button>Save Post</button>
22            </form>
23          </div>
24          <div style="border: 3px solid black;">
25            <h2>All Posts</h2>
26            @foreach($posts as $post)
27            <div style="background-Color: gray; padding: 10px; margin: 10px;">
28                <h3>{{$post["title"]}} by {{$post->user->name}}</h3>
29                {{$post["body"]}}
30                <p><a href="/edit-post/{{$post->id}}">Edit</a></p>
31                <form action="/delete-post/{{$post->id}}" method="POST">
32                    @csrf
33                    @method('DELETE')
34                    <button>Delete</button>
35                </form>
36            </div>
37            @endforeach
38          </div>
39    @else
40    <div style = "border: 3px solid black">
41        <h2>Register</h2>
42        <form action="/register" method= "POST">
43            @csrf
44            <input type="text" placeholder ="name" name = "name">
45            <input type="text" placeholder ="email" name = "email">
46            <input type="password" placeholder ="password" name ="password">
47            <button>Register</button>
48        </form>
49    </div>
50    <div style = "border: 3px solid black">
51        <h2>Login</h2>
52        <form action="/login" method= "POST">
53            @csrf
54            <input type="text" placeholder ="name" name = "loginname">
55            <input type="password" placeholder ="password" name ="loginpassword">
56            <button>Register</button>
57        </form>
58    </div>
59    @endauth
60
61 </body>
62 </html>
```