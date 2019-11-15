
import UIKit

     class ViewController2: UIViewController {


           @IBOutlet weak var menuBtn: UIButton!
    
         @IBOutlet weak var menuViewContraint: NSLayoutConstraint!
    
    
         @IBAction func menuTap(_ sender: UIButton) {
        
        
           manuContraint()
        
        }
   
    @IBOutlet weak var backgroundBtnContraint: NSLayoutConstraint!
    
    @IBAction func menuBackGroundBtnTap(_ sender: UIButton) {
        manuContraint()
    
       }
    
    func manuContraint(){
        
        
        if menuViewContraint.constant == 0 {
            
            menuViewContraint.constant = self.view.frame.width - self.view.frame.width/4
        }else{
            
            menuViewContraint.constant = 0
        }
        
      
        
        
        if backgroundBtnContraint.constant == 0 {
            backgroundBtnContraint.constant = self.view.frame.width
        } else {
            
            backgroundBtnContraint.constant = 0
        }
        
        UIView.animate(withDuration: 0.5) {
            self.view.layoutIfNeeded()
        }
    }
    
    override func viewDidLoad() {
        super.viewDidLoad()

        // Do any additional setup after loading the view.
        self.view.backgroundColor = .green
        
    }
    
      }
