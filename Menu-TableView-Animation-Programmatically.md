
import UIKit



class ViewController: UIViewController, UITableViewDelegate, UITableViewDataSource{
    
    
    
    var menuViewContraint: NSLayoutConstraint!
    var backgroundBtnContraint: NSLayoutConstraint!
    
    
    let menuArray = [ "Arabic", "English", "Bangla", "Malay", "Chinese", "Hindi"]
    
    let menuTableViewCell_Id = "menutableviewCellid"
    
    let menuButton: UIButton = UIButton.init(type: .custom)
    
    @objc func menuBtnTap(_ sender: UIButton) {
        
        manuContraint()
        
        
        if menuButton.isSelected == true {
            menuButton.setTitle("Menu", for: .normal)
            menuButton.isSelected = false
            
        }else{
            menuButton.setTitle("Cancel", for: .normal)
            menuButton.isSelected = true
            
        }
        
    }
    
    
    @objc func menuBackGroundBtnTap(_ sender: UIButton) {
        manuContraint()
        
    }
    
    
    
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
        
        navigationSetup()
        
        setup()
    }
    
    
    func navigationSetup(){
        
        // normal navigation bar item
        //        let menuButton   = UIBarButtonItem(title: "Menu", style: .plain, target: self, action: #selector(menuBtnTap))
        //        navigationItem.leftBarButtonItem = menuButton
        
        
        menuButton.setTitle("Menu", for: .normal)
        menuButton.setTitleColor(#colorLiteral(red: 0.2196078449, green: 0.007843137719, blue: 0.8549019694, alpha: 1), for: .normal)
        menuButton.translatesAutoresizingMaskIntoConstraints = false
        menuButton.addTarget(self, action:  #selector(menuBtnTap), for: .touchUpInside)
        let menuBarButton = UIBarButtonItem(customView: menuButton)
        
        navigationItem.leftBarButtonItem = menuBarButton
        
        menuButton.widthAnchor.constraint(equalToConstant: 70).isActive = true
        menuButton.heightAnchor.constraint(equalToConstant: 50).isActive = true
        
        
        
    }
    
    //    let cancelBtn: UIButton = {
    //
    //        let btn = UIButton()
    //        btn.setTitle("Cancel", for:  .normal)
    //        btn.backgroundColor = UIColor.blue
    //        btn.addTarget(self, action: #selector(menuBtnTap),for: .touchUpInside)
    //        return btn
    //    }()
    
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
    
    
    let menuTableView: UITableView = {
        
        let tableView = UITableView()
        tableView.backgroundColor = .lightGray
        tableView.translatesAutoresizingMaskIntoConstraints = false
        return tableView
    }()
    
    func setup(){
        
        
        self.view.addSubview(menuBackGroundBtn)
        self.view.addSubview(menuView)
        
        //        cancelBtn.frame = CGRect(x: 10, y: 100, width: 100, height: 50)
        //        self.view.addSubview(cancelBtn)
        
        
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
        
        
        menuTableView.dataSource = self
        menuTableView.delegate = self
        
        self.menuView.addSubview(menuTableView)
        
        menuTableView.register(UITableViewCell.self, forCellReuseIdentifier: menuTableViewCell_Id)
        
        menuTableView.topAnchor.constraint(equalTo: self.menuView.topAnchor, constant: 0).isActive = true
        menuTableView.leftAnchor.constraint(equalTo: self.menuView.leftAnchor, constant: 0).isActive = true
        menuTableView.rightAnchor.constraint(equalTo: self.menuView.rightAnchor, constant: 0).isActive = true
        menuTableView.bottomAnchor.constraint(equalTo: self.menuView.bottomAnchor, constant: 0).isActive = true
        
        
    }
    
    func numberOfSections(in tableView: UITableView) -> Int {
        return 1
    }
    
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return menuArray.count
    }
    
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        
        let cell = tableView.dequeueReusableCell(withIdentifier: menuTableViewCell_Id, for: indexPath)
        
        cell.textLabel?.text = menuArray[indexPath.row]
        
        return cell
    }
    
}

