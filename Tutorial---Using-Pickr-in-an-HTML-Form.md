<img width="561" alt="Screen Shot 2019-08-26 at 1 15 14 PM" src="https://user-images.githubusercontent.com/41436820/63709079-1a68a200-c804-11e9-9a65-64485fe2f8b8.png">

A [common issue](https://github.com/Simonwep/pickr/issues/140) that [we receive](https://github.com/Simonwep/pickr/issues/123) concerns [using `pickr` as an input for HTML forms](https://github.com/Simonwep/pickr/issues/110).

One common suggestion is that we polyfill `input[type=color]`, but in order to keep the bundle as small as possible and for more software versatility, we have decided against this. In this tutorial I will show you how to use `pickr` inside of HTML Forms.

Let's start with our HTML:

```HTML
<form action="/api" method="post">
	<h3>My Favorite Color</h3>
	<p>Please let us know what your favorite color is</p>

	<div class="pickr-wrapper">
		<div>Select a color: </div>
		<div ref="colorPicker"></div>

		<input class="color-value" ref="color" name="color" type="text">
	</div>

	<input type="submit">
</form>
```

As you may already see, we are simply going to hide an `input[type=text]` in our form that will receive the color and be sent in the form. For this, we need a little bit of JS:

```JS
pickr.on('save', (color, instance) => {
	this.$refs.color.value = color.toHEXA();
});
```

Where `pickr` is a reference to your `pickr` object that you created with `Pickr.Create()`. Then, all we need to do is hide our helper `input[type=text]` with a little css rule:

```CSS
.color-value {
	display: none;
}
```

And we have successfully integrated `pickr` into the native HTML Form. 

Happy coding! :)