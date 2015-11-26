# Welcome to the Takeanote wiki!
This plugin is for taking notes online, while checking out website. This plugin could be helpful for those who are creating content for competition exam aspirant. It will help aspirants take notes on the go.

### Purpose
I am learning to create javascript plugin. This is my first ever plugin. Progress is fine, however not much has been created till this writing.

### Progress
Till now only a panel could be created with some customization. There are to alignment for the panel top and bottom. Panel show and hide function is working.

### Usage:
HTML:

   `<div class="foo"></div>`

Javascript:

    `$('foo').takeanote({
      'location' : 'top',
      'ui' : {
          'header' : {
              'background' : '#000000'
           }
      }
    });`