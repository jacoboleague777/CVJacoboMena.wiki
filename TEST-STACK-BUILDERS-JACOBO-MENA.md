//PICO Y PLACA

// Creado por Jacobo A. Mena P. TELF: 0983519881 GMAIL: jacobomenaparreno@gmail.com

var licensePlateNum:String; //LicensePlate CODE, YOU CAN WRITE SYMBOLS NUMBERS. FOR EXAMPLE: NumeroDePlaca QPR 29308
var year: String; var month: String; var day: String; //DATE
var hour:int; var min:int; //TIME INPUT
var today : Date = System.DateTime().Now; // OPTIONAL, THIS VARIABLES IS NOT IN USE.
var nameDay: String;          

var dcant:int=0;//Restrictions Today PICO Y PLACA	
var cant:int=0; //YOU CANT ROAD IF VALUE IS 1


function Start () {}

function Update () {
     
      var dateINPUT : Date = System.DateTime(parseInt(year),parseInt(month),parseInt(day)); 
        nameDay=dateINPUT.ToString("dddd");//NOW WE HAVE THE NAME OF THE DAY.

       var licenseRestriction = licensePlateNum.Substring(licensePlateNum.Length-1); //DAY RESTRICTION
       var licenseDay = parseInt(licenseRestriction);

        if (nameDay =="Monday"){if (licenseDay > 0 && licenseDay < 3){dcant=1;}
       else dcant=0; }
        if (nameDay =="Tuesday"){if (licenseDay > 2 && licenseDay < 5){dcant=1;}
       else dcant=0;}
       if (nameDay =="Wednesday"){if (licenseDay > 4 && licenseDay < 7){dcant=1;}
       else dcant=0; }
        if (nameDay =="Thusday"){if (licenseDay > 6 && licenseDay < 9){dcant=1;}
       else dcant=0;}
       if (nameDay =="Friday"){if (licenseDay == 9) dcant=1; else if (licenseDay == 0) dcant =1; 
       else dcant=0; }
        if (nameDay =="Saturday"){dcant=0;} if (nameDay =="Sunday"){dcant=0;}

      if(dcant == 0){cant=0;}

        //TIME RESTRICTIONS
      if(dcant == 1){
        if (hour==9){if (min<31){ cant=1;} else cant=0;} 
        else  if(hour> 6 && hour <9){cant= 1;} 
        else if (hour==19){if (min<31) {cant=1;} else cant=0;}
        else if(hour> 15&& hour <19){cant= 1;} else cant=0;
      
     if (cant==1){}//OUTPUT!!!
     if (cant==0){}//OUTPUT!!!
     }
     }
