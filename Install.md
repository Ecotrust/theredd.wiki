# Installation  #

    git clone https://github.com/Ecotrust/theredd.git

### Make sure you have codekit installed.  

[Codekit](http://incident57.com/codekit/)

**Note:** Other SASS compilers will work as well. Use whatever SASS compiler you feel comfortable using.   

**Note:** There are plans to use a terminal task manager for compiling as opposed to compiling software. This will allow for ease of distribution and contribution.   


### Set up SASS compiler

- Open codekit app
- Add project
- Edit any file in /scss directory
- Compiled output is in /css/style.css

### SASS  

- reddonsalmon.com uses SASS and compiles to CSS  
- The /scss directory contains module SASS files  
- Any file beginning with an `_` is a module  
- Styles are mobile first, meaning that the styles are created using the smallest view width first
- Media queries use `em` to allow for greater flexibility as there will be many different devices viewing site  
- `em` is based on device implementation which is generally 16px. Meaning `1em` = `16px` and `.5em` = `8px` etc...  
  
____

	_20_32h.scss    // styles for browser windows greater than 20em (~320px)
	_26.scss 		// width greater than 26em (~416px)
	_38h.scss 		// height greater than 38em
	...
	_base.scss  	// general styles for smallest screens. 
					// these styles may be overwritten in other sass modules or may be used for all screen sizes
	_fullpage.scss  // styles for fullpage.js jquery plugin
	_landscape.scss // mobile devices in landscape view
	_normalize.scss // normalizer library
	_print.scss  	// styles for print
	_vars.scss  	// sass variables and mixins
	style.scss  	// imports all modules into one file


### Fonts   

- Site fonts use cloud.typography.com and are found in the `499108` folder. 
