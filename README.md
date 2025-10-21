<!DOCTYPE html>
<html>
<body bgcolor="yellow">
<form method="post" action="form.aspx">
<fieldset>
<legend>Personal Details</legend>
<table>
<tr><td>
First Name : <input type="text"><br><br>
Last Name :<input type="text"><br><br>
Gender : <input type="radio" name="gender">Male
<input type="radio" name="gender">Female<br><br>
Age : <input type="number" min="18" max="90">(Enter between 18 upto 80)<br><br>
</td><td>
<lable for="region">Birth place:
<select multiple="multiple">
<option value="01">SNNPR</option>
<option value="02" selected>Addis Ababa</option>
<option value="03">Oromiya</option>
<option value="04">Amhara</option>
<option value="01">Tigray</option>
<option value="02" >Harar</option>
<option value="03">Somale</option>
<option value="04">Gambela</option>
</select> (SNNPR, Addis Ababa, <br>Oromiya, Amhara, Tigray, Harar, 
Somale&Gambela)<br><br>
Write your short story:<br><textarea cols=50 rows=5></textarea>
</td></tr></table>
</fieldset>
<fieldset>
<legend>Educational Background</legend>
<lable for="Prim">Primary school</lable>
<input type="text" id="prim"><br><br>
Year From:<input type="date">To<input type="date"><br><br>
<lable for="Sec">Secondary school</lable>
<input type="text" id="sec"><br><br>
Year From:<input type="date">To<input type="date"><br><br>
<lable for="cu">College/ Univeristy</lable>
<input type="text" id="cu"><br><br>
Year From:<input type="date">To<input type="date"><br><br>
<lable for="spe">Field of specialization:</lable>
<select name="specialization">
<option value="01">Information system</option>
<option value="02" selected>Information technology</option>
<option value="03">Informatics</option>
<option value="04">Computer science</option>
</select> (Information system, Information technology, Informatics & Computer science) 
</fieldset>
<fieldset>
<legend>General Information</legend>
<table><tr><td>
Select your best color : <input type="color"><br><br>
Range your interest : Low <input type="range"> <br><br>
</td><td>Choose your hobbies<br>
<input type="checkbox" name="hobby1" value="Football">Football
<input type="checkbox" name="hobby1" value="Movies">Movies<br>
<input type="checkbox" name="hobby2" value="Reading">Reading
<input type="checkbox" name="hobby1" value="driving">Driving<br>
<input type="checkbox" name="hobby1" value="Chatting">Chatting
<input type="checkbox" name="hobby3" value="Swimming">Swimming<br>
</td></tr></table>
</fieldset>
<fieldset>
<legend>Contact Information</legend>
<lable for="phone">Phone Number</lable>
<input type="number" id="phone"><br><br>
<lable for="email">E-mail</lable>
<input type="email" id="email" placeholder="somename@domain.com"><br><br>
<lable for="office">Office Number</lable>
<input type="number" id="office"><br><br>
</fieldset>
<input type=Submit value="Apply Now" >
<input type=reset value="Clear Form">
</form>
</body>
</html>
