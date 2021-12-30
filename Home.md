# Technical Design Document [Incremental Games dengan Firebase Server]


**Content version history:**
  
    Time        Ver     Author   Changes/improvement  
    27-12-2021  1.0     Michael  Fitur save dan load
						
## Table of Content  
Template Version history 
Content version history  
Table of Content  
1. [Introduction](https://github.com/weissmann123/Firebase-Incremental-Game/wiki/Home/_edit#1-introduction)  
2. [Technical Overview](https://github.com/weissmann123/Firebase-Incremental-Game/wiki/Home/_edit#2-technical-overview)  
2.1 Target System Requirements  
2.2 Tools Used   
2.3 Engines & Middleware   
2.4 File Format    
2.5 Technical Code  
3. [Technical Feature](https://github.com/weissmann123/Firebase-Incremental-Game/wiki/Home/_edit#3technical-feature)   
3.1 Feature A5  
3.2 Feature B6  
4. [Technical Design](https://github.com/weissmann123/Firebase-Incremental-Game/wiki/Home/_edit#4technical-design)   
4.1 System Architecture  
4.2 Class Diagram    
4.3 Database Diagram  
5. Administrative Data  
5.1 Server  
5.2 Database  
5.3 Other  

 
# 1. Introduction  
Incremental Game ini adalah game clicker, player harus mengklik button koin sebanyak mungkin untuk mendapatkan resource yang dapat digunakan untuk upgrade atau level up job dari player dan meningkatkan jumlah gold per klik setiap job level up.


**1.1 Purpose & Objective**  
Incremental Game ini bertujuan untuk menghibur pemain yang suka main casual game dalam waktu luangnya. Target dari game ini adalah mendapatkan gold sebanyak mungkin dan level up job untuk dapat meningkatkan jumlah gold yang dihasilkan per klik dan mendapatkan achievement saat suatu kondisi tertentu telah terpenuhi.

**1.2	Project Scope**  
Fitur aplikasi incremental game:  
- Klik icon koin di tengah layar untuk mendapatkan gold  
- Level up job di tab scroll view kanan layar  
- Setiap job level up, jumlah gold per klik bertambah  
- Ada achievement jika kondisi tertentu sudah terpenuhi  
- Data player dapat disimpan di local atau cloud (firebase)



# 2. Technical Overview  
**2.1 Target System Requirements**  
Platform/OS: Android 4.1 API level 16  
RAM: 512 MB

**2.2	Tools Used**     
 
    Users    Tool      Use    
    Program  Unity     2018.3.3.f1   
    Program  Java SDK  jdk_v1.8.0 and jre_v1.8.0 

  
		
**2.3	Engines & Middleware**  
Game ini menggunakan unity2D karena tipe unity2D lebih cocok dan mendukung dalam pembuatan fitur incremental game ini.Game ini juga menggunakan firebase untuk menyimpan data di cloud.


**2.4	File Format**
Format:  
    
    File  typeExtension  Description
    Save  .json          Menyimpan Data seperti Gold
    Code  .cs            Game Script
		
		

**2.5	Technical Code**    

**2.5.1 Technical specification**  
Type and description 
Platform : Android  
Language : C#
	
	

 

# 3	Technical Feature  

**3.1	Fitur A**  

Klik button koin / level up untuk mendapatkan gold lebih banyak per kliknya.

**3.1.1	Solution 1**  

Menggunakan fitur UI/Canvas agar dapat membuat tombol button dan fitur lain. 

**3.1.2	Solution 2**    

Membuat script untuk tombol - tombol sesuai fitur yang ingin dibuat agar ada eventnya jika di klik.  

**3.1.3	Selected Implementation**   
   
Membuat UI Canvas sebagai wadah untuk button - button seperti koin dan level up job, setelah itu membuat script untuk masing - masing button. Koin besar dipasang di tengah layar, sedangkan button level up job dipasang dalam scroll view yang ada di kanan layar.

**3.2	Fitur B**  

Membuat fitur save local dan cloud agar progress game dapat disimpan.

**3.2.1	Solution 1**  
  
Membuat scene baru dengan UI Canvas dan menambahkan button untuk save ke cloud dan save ke local file

**3.2.2	Solution 2**  
  
Membuat script agar tombol save ke local dan cloud bisa berfungsi. Untuk save ke cloud menggunakan firebase.  

**3.2.3	Selected Implementation**  
  
Membuat scene baru khusus untuk save file, membuat UI Canvas sebagai wadah untuk 2 button local dan cloud. Setelah itu membuat script untuk metode save data. Juga import library Firebase agar unity bisa mengakses firebase. 


# 4	Technical Design  

4.1	[Class Diagram](https://github.com/weissmann123/Firebase-Incremental-Game/blob/main/Diagram%201%20DILo.PNG)  



4.2	[Activity Diagram](https://github.com/weissmann123/Firebase-Incremental-Game/blob/main/DILo%20Diagram%202.PNG)





5	Administrative Data
5.1	Server
Item	Value	Note
Host IP		
Domain name		
Username		
Password		
5.2	Database
Item	Value	Note
Host IP		
Domain name		
Server username		
Sserver password		
DB username		
DB password		
5.3	Other
Item	Value	Note
Google store account		
Apple developer id		
Username		
Password		


