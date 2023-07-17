# HTML Syntaxes

HTML is a markup language that can display websites. on Risu, this can be used to style the chat with inline styles.

HTML in Risu is mostly used with [[Regex Script]], because it costs lot of tokens if you use it alone.

For simple example, If you put `<div style="border:1px solid green;padding: 2px">Hello World</div>`, It would shown as:

![image](https://github.com/kwaroran/RisuAI/assets/116663078/61bb2982-5032-4cc8-9b28-f5f0d182fc22)

With complex HTML, you can do something like this:

![image](https://github.com/kwaroran/RisuAI/assets/116663078/60a9458c-46dd-4f6b-9c19-6603e22537aa)

# Learning

HTML is large and complex, so I we cannot tell all about it here.
However, The Basics are simple.

HTML looks like `<div>data</div>`. the `<div>` is a opening tag, and the `</div>` is a closing tag. `data` would be the data that would be inside the html.

To apply styles, add `style="something"`, like `<div style="border:1px solid green;">data</div>`
The string inside style is CSS, which styles the html tag.

and thats it! if you want to know about HTML and styles, check out [[W3School|https://www.w3schools.com/html/default.asp]] and [[Mozila Web Docs|https://developer.mozilla.org/ko/]].

# Extra Info

Unsafe HTML/CSS would be ignored in Risu.