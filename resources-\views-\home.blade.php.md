- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
- Line :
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