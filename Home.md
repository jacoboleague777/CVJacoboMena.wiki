Some scripts
FIRST EXAMPLE
var pathText : UI.Text;

function JacImprimir (){ JacPrint();}
function JacPrint(){Screen.SetResolution (2000, 1200, false); yield WaitForSeconds (3);

Application.CaptureScreenshot(Application.persistentDataPath + "imagenexportada.png"); //MAC///

pathText.text =  "La imagen exportada se encuentra en la siguiente dirección:      " + Application.persistentDataPath+"/imagenexportada.png";
Screen.SetResolution (800, 600, false);

}

SECOND EXAMPLE

var obuno: GameObject; var aqui: GameObject; var padre: GameObject; var rt:RectTransform;

static var siguiente: int=0;  

function Repro1 (){

siguiente += 1;
      
      var hijo = 
      Instantiate(obuno,aqui.transform.position, aqui.transform.rotation);
      hijo.transform.parent= padre.transform;
        
    if (siguiente>8){
    rt.sizeDelta.y += 58;}
    //new Vector2(100, 100);}

}
