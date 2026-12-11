You can use **General RVC Model Library Index** to create a index that allows users to quickly download models from directed places with everything ready to use!

Explenation:  
    Definitions of special terms used below:

      Mirror-adaptive link format: a dictionary whose entries take the form
      {"Default": "default link", "country code": "mirror link", ...}. A link may
      normally be either an absolute link or a relative path relative to BaseURI;
      however, if BaseURI is "None", the link must be an absolute link, and when an
      absolute path is used it must begin with HTTP(S)://.

    {
      "DBName": "", -> String, database name

      "IndexVersion": 1, -> Int, index version number

      "BaseURI": {} -> Mirror-adaptive link format, may be empty, "None" disables it, must not be a relative path; if it ends with "/", the relative paths below omit the leading "/", and vice versa

      "DBIcon": "", -> String, database icon, an image link beginning with HTTP(S)://, may be empty, "None" disables it

      "DBDescription": "", -> String, database description, "None" disables it

      "DBAuthor": "", -> String, database author, "None" disables it

      "DBSite": "", -> String, database website, a site beginning with HTTP(S)://, may be empty, "None" disables it

      "Models": [ -> List, model table, may be empty
        {
          "Name": "", -> String, model name

          "Icon": {}, -> Mirror-adaptive link format, model icon, may be empty, "None" disables it

          "Model": {}, -> Mirror-adaptive link format, model file, may be empty, "None" disables it

          "Index": {}, -> Mirror-adaptive link format, model index file, may be empty, "None" disables it

          "Pitch": 0, -> int, a value between -24 and 24 deciding the Pitch used for the model

          "IndexRate": 0 -> int, a value between 0 and 100 deciding the index rate
        },
        {
          // ...
        }
      ],

      "Childs": [ -> List, sub-database table, may be empty
        "" -> String, absolute link pointing to the sub-database file
        // ...
      ]
    }

Example File:  

    {
      "DBName": "",
      "IndexVersion": 1,
      "BaseURI": {},
      "DBIcon": "",
      "DBDescription": "",
      "DBAuthor": "",
      "DBSite": "",
      "Models": [
        {
          "Name": "",
          "Icon": {},
          "Model": {},
          "Index": {},
          "Pitch": 0,
          "IndexRate": 0
        }
      ],
      "Childs": [
        ""
      ]
    }
