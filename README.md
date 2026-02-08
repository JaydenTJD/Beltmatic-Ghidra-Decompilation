<h1>How to set up</h1>
<h3>Start by going downloading the repo as a .zip file by clicking code > Download .zip</h3>
<img width="405" height="343" alt="image" src="https://github.com/user-attachments/assets/5c8f1040-ebbb-4e51-b60e-67f2ade23dac" />
<p>Then extract to a folder somewhere on your computer</p>
<h3>Download the db.2.gbf file from the releases page (Yes, I know it's a Gigabyte but there's nothing I can do about it)</h3>
<img width="1222" height="326" alt="image" src="https://github.com/user-attachments/assets/f30ad0e6-4e9a-4e3a-8fe8-97de05e6a7e2" />
<p>Place the file into the Beltmatic-Ghidra-Decompilation/BeltDecomp.rep/idata/00/~00000002.db folder (Should be next to db.1.gbf)</p>
<h3>Install <a href="https://github.com/NationalSecurityAgency/ghidra/releases/latest">Ghidra</a> from the official repo</h3>
<p>Then run the program (ghidraRun.bat) and open the project by clicking File > Open Project</p>
<img width="221" height="76" alt="image" src="https://github.com/user-attachments/assets/0766e585-bcd6-4d0f-af68-f1f70b60e778" />
<p>It will prompt you to select a folder, choose the Beltmatic-Ghidra-Decompilation from wherever you extracted it earlier</p>
<p>The top left should look like this now</p>
<img width="270" height="200" alt="image" src="https://github.com/user-attachments/assets/c636a557-c72c-4a56-aad2-28953d251b03" />
<p>Double-click on the GameAssembly.dll file and it should take you to a screen that looks similar to this</p>
<img width="1916" height="880" alt="image" src="https://github.com/user-attachments/assets/1705f1bb-fae9-4648-acf0-d31ee8143133" />
<p>It may automatically take you to this instead of you having to open the GameAssembly.dll file</p>
<p>You may also have to go to Window > Functions to see the panel on the left</p>
<h3>The fun (ish) part!</h3>
<p>You have now succesfully opened the project! You can use the Filter text box under the Functions panel to search through the methods</p>
<p>When you see one you like, click on it (single click) and go to Window > Decompiler</p>
<img width="655" height="344" alt="image" src="https://github.com/user-attachments/assets/67aee52a-ae86-4840-a9b2-79117b52464a" />
<p>You should see a window similar to this pop up and within a few seconds to a few minutes there will be semi-readable c-like code that you can copy</p>
