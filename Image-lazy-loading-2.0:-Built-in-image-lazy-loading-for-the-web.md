Last year I made a youtube video titled [Shopify Theme Developer Tutorial: Lazy Load Images for faster page load times](https://www.youtube.com/watch?v=cIXSZtXPm3M). However this seems to be an outdated technique at least for lazy loading images using the img tag. So below and in my new video I will attempt to provide a tutorial on a built in way to lazy load images.


Wait.. what is lazy loading?

It's a technique used the delaying of non-critical resources until they are needed. Lazy loading does not need to apply to only images, it be used for other resources such as videos, iframe, script files and more.

Back to built in lazy loading on the web. 

Last year popular chromium based browsers allowed for browser level image lazy loading.

Previously web developers used the popular [lazysizes js library](https://afarkas.github.io/lazysizes/index.html) for lazy loading images. It was even a default library for almost all Shopify themes.

Using the lazy sizes library we would need to:

1.  Add the lazy sizes library script
2.  Add class "lazy load" to the img we wanted to lazy load
3.  Remove image url from the src attribute.
4.  Add the image url we want to lazy load to the data-src attribute.

To implement the browser level lazy loading:

1. Simply add the property `loading='lazy'` to the img tag `<img src="https://path-to-image-of-hasan" loading="lazy" alt="Image of Hasan"/>`

Benefits of the browser level lazy loading:

* Easier to implement
* Does not rely on a JS library (improved performance)
* Better data saving

Disadvantages of the browser level lazy loading: 

* Not currently supported by non-chromium browsers e.g. Safari (although it is currently an experimental feature in Safari so is close to being supported).
* Does not support lazy loading background images

Handling browsers who do not support this feature:

Whilst some browsers does not support browser level lazy loading, it is possible to use a script to use the new implementation in browsers that support it only and old implementation for the other browsers.

```
<script>
    if ('loading' in HTMLImageElement.prototype) {
      const images = document.querySelectorAll('img[loading="lazy"]');
      images.forEach(img => {
        img.src = img.dataset.src;
      });
    } else {
      // Dynamically import the LazySizes library
      const script = document.createElement('script');
      script.src =
        'https://cdnjs.cloudflare.com/ajax/libs/lazysizes/5.1.2/lazysizes.min.js';
      document.body.appendChild(script);
    }
  </script>
```

The above script checks if the loading attribute is supported and if so adds the image url in the data-src attribute to the src attribute to all the images you would like to lazy load. If loading attribute is not supported the lazy sizes library is used.

The img tag using the above script would look something like this `<img data-src="https://path-to-image-of-hasan" loading="lazy" class="lazyload" alt="Image of Hasan"/>`

In Shopify liquid there is also a way to lazy load using Shopify image_tag filter. 
`{{- settings.favicon | image_url: width: 2000 | image_tag: loading: 'lazy' -}}`

References:

https://web.dev/browser-level-image-lazy-loading/
https://shopify.dev/api/liquid/filters/html-filters#additional-attributes





