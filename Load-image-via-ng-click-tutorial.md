General use for loading an image is to use the <code>img-cropper-fileread</code> directive on an _input_ element. However, it is also possible to load an image using an <code>ng-click</code> directive which can be added to elements such as an anchor. This can be achieved by implementing the following.

1. An _input element_ is still required but can be hidden using <code>ng-hide</code>. The input element needs an id tag but can be called anything. Add to this element the <code>img-cropper-fileread</code> directive.

> Example
> ```javascript
> <input type="file" id="fileInput" ng-hide="true" img-cropper-fileread image="cropper.sourceImage"/>
> ```

2. In your controller add an object to your scope. A directive will later add a function to this object.

> Example
> ```javascript
> $scope.filepicker = {};
> ```

3. Add an anchor element. On the anchor element add an <code>ng-click</code> directive and pass in the object that you created on the scope. Ensure it calls a function called <code>load</code> (this will be added by the directive) which requires the name of the id that was assigned to the _input_ element. Finally add the <code>img-cropper-fileread-call</code> directive which expects the object that we created in our controller.

> Example
> ```javascript
> <a href ng-click="filepicker.load('#fileInput')" img-cropper-fileread-call control="filepicker">click me</a>
> ```

<a class="jsbin-embed" href="http://jsbin.com/loheru/2/edit?html,js,output">Example with JSBin</a><script src="http://static.jsbin.com/js/embed.js"></script>