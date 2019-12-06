
import UIKit



class ViewController: UIViewController {
    
    
    
    var menuViewContraint: NSLayoutConstraint!
    var backgroundBtnContraint: NSLayoutConstraint!
    
    
    @objc func menuBtnTap(_ sender: UIButton) {
        
        manuContraint()
        
    }
    
    
    @objc func menuBackGroundBtnTap(_ sender: UIButton) {
        manuContraint()
        
    }
    
    
    
    //func manuContraint(){
    //
    //
    //    if menuViewContraint.constant == 0 {
    //
    //        menuViewContraint.constant = self.view.frame.width - self.view.frame.width/4
    //
    //    }else{
    //
    //        menuViewContraint.constant = 0
    //    }
    //
    //
    //
    //
    //    if backgroundBtnContraint.constant == 0 {
    //        backgroundBtnContraint.constant = self.view.frame.width
    //    } else {
    //
    //        backgroundBtnContraint.constant = 0
    //    }
    //
    //    UIView.animate(withDuration: 0.5) {
    //        self.view.layoutIfNeeded()
    //    }
    //}
    
    func manuContraint(){
        
        
        
        if menuViewContraint.constant == 0 {
            
            // if self.menuView.frame.width == 0 { // this also ok
            
            menuViewContraint.constant = self.view.frame.width/2
            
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
        
        
        
        setup()
    }
    
    let menuBtn: UIButton = {
        
        let btn = UIButton()
        btn.setTitle("menu", for:  .normal)
        btn.backgroundColor = UIColor.blue
        btn.addTarget(self, action: #selector(menuBtnTap),for: .touchUpInside)
        return btn
    }()
    
    let menuBackGroundBtn: UIButton = {
        
        
        let btn = UIButton()
        btn.backgroundColor = UIColor.black.withAlphaComponent(0.7)
        btn.translatesAutoresizingMaskIntoConstraints = false
        btn.addTarget(self, action: #selector(menuBackGroundBtnTap),for: .touchUpInside)
        
        
        return btn
        
    }()
    
    let menuView: UIView = {
        
        let view = UIView()
        view.backgroundColor = .green
        view.translatesAutoresizingMaskIntoConstraints = false
        return view
    }()
    
    
    func setup(){
        
        
        self.view.addSubview(menuBackGroundBtn)
        self.view.addSubview(menuView)
        
        menuBtn.frame = CGRect(x: 10, y: 100, width: 100, height: 50)
        self.view.addSubview(menuBtn)
        
        
        //      self.backgroundBtnContraint = menuBackGroundBtn.widthAnchor.constraint(equalToConstant: 100) // initial width
        self.backgroundBtnContraint = menuBackGroundBtn.widthAnchor.constraint(equalToConstant: 0)  // initial width
        self.backgroundBtnContraint.isActive = true
        
        menuBackGroundBtn.topAnchor.constraint(equalTo: self.view.topAnchor, constant: 0).isActive = true
        menuBackGroundBtn.leftAnchor.constraint(equalTo: self.view.leftAnchor, constant: 0).isActive = true
        menuBackGroundBtn.bottomAnchor.constraint(equalTo: self.view.bottomAnchor, constant: 0).isActive = true
        
        
        self.menuViewContraint = menuView.widthAnchor.constraint(equalToConstant: 0)
        self.menuViewContraint.isActive = true
        
        menuView.topAnchor.constraint(equalTo: self.view.topAnchor, constant: 0).isActive = true
        menuView.leftAnchor.constraint(equalTo: self.view.leftAnchor, constant: 0).isActive = true
        menuView.bottomAnchor.constraint(equalTo: self.view.bottomAnchor, constant: 0).isActive = true
        
        
    }
    
}

