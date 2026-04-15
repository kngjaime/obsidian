
<%*

// 1. Extract date logic

let currentFileName = tp.file.title;

let fileNameMatch = currentFileName.match(/(\d{2})-(\d{2})-(\d{2})-(\w+)/);

let year, month, day, dateFull;

  

if (fileNameMatch) {

year = `20${fileNameMatch[1]}`;

month = fileNameMatch[2];

day = fileNameMatch[3];

dateFull = `${fileNameMatch[1]}-${month}-${day}-${fileNameMatch[4]}`;

} else {

// Fallback for notes created from scratch/today

year = tp.date.now("YYYY");

month = tp.date.now("MM");

day = tp.date.now("DD");

dateFull = tp.date.now("YY-MM-DD-dddd");

}

  

// 2. Navigation Calculations

let currentDate = moment(`${year}-${month}-${day}`, 'YYYY-MM-DD');

let prevDate = currentDate.clone().subtract(1, 'd');

let nextDate = currentDate.clone().add(1, 'd');

  

let prevPath = `R/journal/${prevDate.format('YYYY')}/${prevDate.format('MM')}/journal-${prevDate.format('YY-MM-DD-dddd')}`;

let nextPath = `R/journal/${nextDate.format('YYYY')}/${nextDate.format('MM')}/journal-${nextDate.format('YY-MM-DD-dddd')}`;

  

// 3. Move file to journal folder after 500ms (allows template to finish rendering)

setTimeout(async () => {

try {

const targetFolder = `R/journal/${year}/${month}`;

const targetPath = `${targetFolder}/journal-${dateFull}.md`;

const currentPath = tp.file.path(true);

// Only move if in root (newly created file)

if (!currentPath.includes("/")) {

if (!await app.vault.adapter.exists(targetFolder)) {

await app.vault.createFolder(targetFolder);

}

if (!await app.vault.adapter.exists(targetPath)) {

const file = app.vault.getAbstractFileByPath(currentPath);

if (file) {

await app.fileManager.renameFile(file, targetPath);

}

}

}

} catch (error) {

// Silently fail - file is still usable in root

}

}, 500);

-%>

Previous day: [[<% prevPath %>|Yesterday]]
Next day: [[<% nextPath %>|Tomorrow]]
  

# Journal for <% dateFull %>

  

## 🎯 Daily Focus

- [ ]

  

## 📝 Notes

- <% tp.file.cursor() %>

  

## 📅 Log

-
