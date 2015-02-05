# Boostrap & scss #

So we want a beautifull and responsive site so we will use Botstrap for that. There is also Foundation that work great but I never used it so I will stick with bootstrap for this tuto.

We also need to keep a clean code css code so we can use sass and compass to build our app and keep our stylesheet readable.

## Compass ##

Because sass files are not understand by your broswer we need ton install compass framework that will translate our .scss files into .css files.

Install compass : 
```
$ sudo gem install compass
``` 
or 
```
$ sudo apt-get install ruby-compass
```

Install grunt compass : 
```
$ npm install grunt-contrib-compass --save-dev
```
Add : 
```
grunt.loadNpmTasks('grunt-contrib-compass');
```
Config : 
```
        compass: {                 
		    dev: {                    
		    	options: {
		    		sassDir: 'app/styles',
		    		cssDir: 'app/styles'
		    	}
		    }
		}
```
Now we will watch our .scss files to compile then everytime we change it. Add this subtask in watch : 
```
			css: {
				files: 'app/styles/*.scss',
				tasks: ['compass']
			}
```

Let's create our first styles.scss files : 
```
@import 'compass/css3';

body {
	background-color : black;
}
```