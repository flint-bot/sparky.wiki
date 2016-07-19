## Examples

#### Markdown

```js
spark.messageSendRoom('Tm90aGluZyB0byBzZWUgaGVyZS4uLiBNb3ZlIGFsb25nLi4u', {
  markdown: '**Hello**, please check out my webpage [here.](http://google.com)',
  files: ['http://company.com/myfile.doc']
})
.then(function(message) {
  console.log('Message sent: %s', message.txt);
})
.catch(function(err){
  console.log(err);
});
```

