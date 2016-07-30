```js
{
  "Program":"F:\node\npm.cmd",
  "Arguments":"test",
  "Filters":["js","html"],
  "DirectoryPath": ""
}
```

## Case is meaningless
You can use camelCase or PascalCase as well for quicksilver.json file

## Parameters meaning
* _Program_ path or full path to program which you want to run example: node, python or F:\node\npm.cmd
* _Arguments_ - arguments for program it might be name of file app.py or app.js or npm parameters
* Filters - it is necessary to give at least one file type. When one of files with following extension will change it will trigger restart program.
* _DirectoryPath_ - path to directory where files are stored. By default it is directory where quicksilver was started

