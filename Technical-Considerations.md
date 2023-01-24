These are a few of the decisions I made to use a certain approach / technology 


## NextJS
I decided to use NextJS vs vanilla React due to NextJS's ability to do both SSG (static site generation), SSR (server side rendering) and hybrid of both on an as-needed basis. This was primarily a performance and long term scalability consideration, as it's fairly easy to use whichever you want, whenever its needed. SSG is great for security and speed, but build times can be long and aren't good with dynamic content. Conversely, SSR is absolutely necessary if working with any kind of unique or dynamic content, but security and speed take a hit. (Nothing is more secure than 'not having' a server, and that's what you get with SSG). 


## localStorage 
I am using localStorage in the application to persist state on refresh. I did this instead of using a database / headless CMS / cookies, because localStorage is simple, secure, and has a storage limit of 5MB +, which is more than enough for the app currently, but is small enough that even egregious errors wouldn't severely hamper performance. Additionally the inherent caches helps improve performance without dealing with the nightmare that are cookies. 

Initially, I used url params to "persist" state on page refresh. This meant loading the `albumID` and `albumTitle` properties into the url (ex.`album/**1-album-name-here**`) and then grabbing the url path and using regex to pull them back apart and hit the `jsonplaceholder` API again. However this ended up being a little more code than I felt comfortable with, and without additional logic to check the resulting data with the current title, ended causing bugs where you could delete half off the title from the URL and the page would still load, and, as a result, cut off half of the title that displayed in the page. 

So, although that was a reliable solution, I decided it was a bit too involved, and it would be much easier to push the initial API call to localStorage, and then grab it on the child page, guaranteeing that the data was pure. 


## Scss + CSS Modules 
The power of SCSS nesting and variables coupled with the native isolation of CSS modules makes css development so much nicer and less chaotic. NextJS uses CSS Modules by default, but I elected to keep them and add a SCSS loader and get the best of both worlds. I was considering also organizing the styles using [ITCSS](https://www.creativebloq.com/web-design/manage-large-css-projects-itcss-101517528), but didn't have time and wasn't sure the implications while also using CSS Modules 

## TypeScript
This one is fairly straightforward; I'm a big believer in type-checking, since javascript is JIT interpreted, there is nothing more frustrating than type errors that could have been caught dev, instead of something silently creating problems, typescript allows this and also provides great hinting as well as pre-compiling, eliminating the need for something like Babel in order to use the lastest ESNEXT features. 

