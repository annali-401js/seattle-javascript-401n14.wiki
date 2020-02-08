# Next and Gatsby

## [CRA vs Gatsby vs Next](https://coffeencoding.com/cra-vs-next-js-vs-gatsby/)
- Next.js a somewhat similar to Create React App, but supports server-side rendering
- What it essentially means is that necessary HTML code is generated from the server itself, based on the URL. So your browser is receiving pre-rendered HTML code, not an empty ‘div’
- Gatsby is something called “Static Site Generator”

## [Gatsby vs Next](https://blog.jakoblind.no/gatsby-vs-next/)
- They both:
   - Generate very performant websites.
   - Creates SPA out-of-the-box.
   - Creates good SEO out-of-the-box
   - Have an awesome developer experience.
- A static site generator generates static HTML on build time. It doesn’t use a server.
- With server-side rendering, it dynamically generates the HTML every time a new request comes in. It uses a server for this.
- When not to use Gatsby
   - If you have lots of content or if you expect your content to grow a lot over time, then static generated web pages is not a good solution for you.