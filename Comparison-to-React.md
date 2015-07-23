Since React is getting a lot of press these days, I figured I'd do a comparison of it vs Blocks.js. Here are the four examples they have on [their homepage](https://facebook.github.io/react/), but done in Blocks.js instead of React. As you can see, they're all shorter (and easier to understand) than their React equivalent.

#A Simple Component
```javascript
var HelloMessage = proto(Block, function() {
  this.name = HelloMessage'
  this.build = function(name) {
    this.add(Text("Hello "+name))
  }
})

HelloMessage('John').attach(mountNode)
```

#A Stateful Component
```javascript
var Timer = proto(Block, function() {
  this.name = 'Timer'
  this.build = function(name) {
    var time = 0
    var interval = setInterval(function() {
      time++
      timeText.text = time
    }, 1000)

    var timeText = Text(0)
    this.add(Text("Seconds Elapsed: "), timeText))

    this.on('parentRemoved', function() {
      clearInterval(interval)
    })
  }
})

Timer().attach(mountNode)
```

#An Application
```javascript
var TodoApp = proto(Block, function() {
  this.name = 'TodoApp'
  this.build = function() {
    this.number = 1
    this.list = List()
    this.input = TextField()
    this.button = Button()        
    this.updateButton()
    
    this.button.on('click', this.addItem)
    this.input.on('keypress', function(event) {
      if(event.which == 13 || event.keyCode == 13) {
         this.addItem()
      }
    })        
    
    this.add(Text('header', 'TODO'), this.list, this.input, input, button)
  }
  
    this.updateButton = function() {
        this.button.text = 'Add #'+this.number
    }   
    this.addItem = function(itemText) {
        this.number++
        this.updateButton()
        this.addItem(this.input.val)
        this.input.val = '' // reset val
    } 
})

TodoApp().attach()
```

# A Component Using External Plugins
```javascript
var MarkdownEditor = proto(Block, function() {
    this.name = 'MarkdownEditor'
    this.build = function() {
        var input = TextArea(), output = Text()
        input.on('change', function() {
            output.text = marked(input.val, {sanitize: true}) // the external plugin code
        })
        
        input.val = 'Type some *markdown* here!'        
        
        this.add(Text('Input'), input, Text("Output"), output)
    }
})


