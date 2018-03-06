## First View (MPV_A)

This is what the user sees when the Mibi-Portal link is opened in a browser.

![MPV_A](https://github.com/SiLeBAT/epi-lab-resources/blob/master/Mibi-Portal_A.png)

The user only sees a login button and a huge central button.<br>
* MPV_A_01: Login button<br>
* MPV_A_02: Upload button. This button can be clicked, after which a file browser opens and only a Probeneinsendebogen can be selected (meaning XLS or XLSX with first sheet name "Einsendeformular"). Another option is to drag and drop a Probeneinsendebogen onto this button. Both options trigger the validation routine; see 
[#14](https://github.com/SiLeBAT/epi-lab-client/issues/14), 
[#16](https://github.com/SiLeBAT/epi-lab-client/issues/16)<br>
Entries can be corrected online and the validation routine will start anew - either 


![MPV_B](https://github.com/SiLeBAT/epi-lab-resources/blob/master/Mibi-Portal_B.png)<br>
* MPV_B_01: Small notice, highlighted; appears, if the user is NOT logged in and uploads a Probeneinsendebogen. If the user clicks the button 'Login', the portal should display the validation result again after the login procedure. The user must be able to save this validation result and to send data directly to BfR (without having to upload the same Probeneinsendebogen again).<br>


![MPV_C](https://github.com/SiLeBAT/epi-lab-resources/blob/master/Mibi-Portal_C4.png)<br>
* MPV_C_01: Mibi-Portal; no function, just for the user to know what this Website is called;<br>
* MPV_C_02: The last button that has been aktivated is shown with a fat white border (in contrast to all the other buttons with a slim white border).<br>
* MPV_C_03: Upload a Probeneinsendebogen; click on button opens a file browser in which only XLS and XLSX can be selected; see 
[#14](https://github.com/SiLeBAT/epi-lab-client/issues/14), 
[#16](https://github.com/SiLeBAT/epi-lab-client/issues/16).<br>
* MPV_C_04: Enter data by hand; click on button opens a new table with file headline (see MPV_C_21), the Probeneinsendebogen column headlines and one empty data row; ; see 
[#17](https://github.com/SiLeBAT/epi-lab-client/issues/17), 
[#18](https://github.com/SiLeBAT/epi-lab-client/issues/18),
[#19](https://github.com/SiLeBAT/epi-lab-client/issues/19),
[#25](https://github.com/SiLeBAT/epi-lab-client/issues/25),
[#26](https://github.com/SiLeBAT/epi-lab-client/issues/26),
[#27](https://github.com/SiLeBAT/epi-lab-client/issues/27).<br>
* MPV_C_05: Validate data; in the user profile the user can choose whether data which were edited online will be validated after a cell was changed or only if this button is clicked.<br>
* MPV_C_06: Edit data; if the user has uploaded and saved data sets which have not been sent to BfR, this button shows the number of rows (here: 12). If this button is clicked, these 12 rows will be shown and errors, warnings and autocorrections will be highlighted in red, yellow and blue.<br>
* MPV_C_07: Send data; clicking the large button starts one of the options preselected by the user:<br>
1. Send data to BfR by email<br>
2. Send data to BfR by email and open file browser to save data as Probeneinsendebogen (for each NRL one file)<br>
3. Send data to BfR by email and open print menu to print the Probeneinsendebogen (for each NRL one file)<br>
3. Send data to BfR by email, open file browser to save data as Probeneinsendebogen and, finally, open print menu<br>
The user can set the preferred option in the user profile or select the option directly by clicking the narrow button on the right of "Daten senden"<br>
* MPV_C_08: Print Probeneinsendebogen; opens print menu to print the Probeneinsendebogen (for each NRL one file)<br>
* MPV_C_09: Save data; if the user wants to keep uploaded data but not yet send them to BfR, data can be stored online. Data rows which were not sent will be shown if button "Daten bearbeiten" is clicked (see MPV_C_06) and all data rows can be seen if button "Meine Daten" is clicked (see MPV_C_10).<br>
* MPV_C_10: My data; shows all data rows the user has uploaded; the total number is shown in the button in the orange circle next to the harddisk symbol; in the user profile the user can set visualisation options:<br>
1. Show all data<br>
2. Show data from this year (this is relevant because every Zoonosen-Stichprobenplan is valid from 1.1. to 31.12.)<br>
3. Show data from last month<br>
4. Show data uploaded/created between [date] and [date]<br>
5. Show last [Number] uploads (e.g. last 10 uploads; if there were nine uploads with two data rows and one upload containing 30 data rows, then 48 data rows will be shown)<br>
6. Sho last [Number] data rows (e.g. 20 rows)<br>
* MPV_C_11: Report problem; in the dropdown box or in the user profile the user can choose (see also MPV_C_07):<br>
1. Send email to BfR<br>
2. Send email to BfR and attach screenshot from current view (similar to ALT+Print)<br>
3. Send email to BfR and attach screenshot of highlighted data row; after clicking the button, the user is requested to click on a data row (e.g. click on row header)<br>
* MPV_C_12: User profile; show user profile<br>
* MPV_C_13: Logout; after logout it should not be possible to reach data again by pushing the browser button 'one page back'.<br>
* MPV_C_14: Dataset name;<br>
structure:<br>
1. for uploaded XLSX: [database ID]" Hochgeladene Datei: "[file name including type]<br>
2. for data typed in online: [database ID][" Online eingegebener Datensatz: "][Laboratory of user]"_"[date and time including seconds]<br>
The idea is to either see only uploaded files (= good overview over uploads) or files with data rows (see each individual data row).
* MPV_C_15: <br>
* MPV_C_16: <br>
* MPV_C_17: <br>
* MPV_C_18: <br>
* MPV_C_19: <br>
* MPV_C_20: <br>
* MPV_C_21: <br>
* MPV_C_22: <br>
* MPV_C_23: <br>