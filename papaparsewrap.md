### papaparsewrap

- export function ReadCsvFromFile(file, onFinishedCallback, delimiter = "", newline = "", skipEmptyLines = true, preview = 0)
  - file: file as blob object 
  - onFinishedCallback: callback, function which shall be executed after csv is read or error occured = (suc, res/err, file) => {doSomething();}
  - delimiter: string, csv delimiter char, default="" (=auto detect)
  - newline: string, csv newline char, default="" (=auto detect)
  - skipEmptyLines, boolean, determines if empty lines in csv are skipped 
  - preview, int,  if > 0 just n=preview rows of your csv file are parsed 
  - TODO implement all papa parse options 
- export async function ReadCsvFromUrl(url, onFinishedCallback, delimiter = "", newline = "", skipEmptyLines = true, preview = 0) 
  - reads file from asynchronously and executes ReadCsvFromFile(...)

- export function ReadCsvFromFilePromise(file, delimiter = "", newline = "", skipEmptyLines = true, preview = 0)
  - just like ReadCsvFromFile, but returns promise object with {suc: true/false, res/err, file}

- export async function ReadCsvFromUrlPromise(url, delimiter = "", newline = "", skipEmptyLines = true, preview = 0)
  - reads file from asynchronously and executes ReadCsvFromFile(...)