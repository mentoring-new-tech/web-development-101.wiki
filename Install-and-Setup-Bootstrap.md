Bootstrap (currently v3.4.1) has a few easy ways to quickly get started, each one appealing to a different skill level and use case. Read through to see what suits your particular needs.

Installing Bootstrap by npm
- npm install bootstrap@4.1.3 jquery@3.3.1 popper.js@1.14.3 --save

Setup Bootstrap
- Open angular.json file and include these lines

"styles": [

	"node_modules/bootstrap/dist/css/bootstrap.css",
	"src/styles.css"
],

"scripts": [

	"node_modules/jquery/dist/jquery.js",
	"node_modules/popper.js/dist/umd/popper.js",
	"node_modules/bootstrap/dist/js/bootstrap.js"
]
