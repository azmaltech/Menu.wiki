import UIKit
import Foundation

class ListCollectionView: UICollectionViewController, UICollectionViewDelegateFlowLayout{
    
    
    var itemValue = ""

    private   let listCellid = "listCellid"
    

    
    override func viewDidLoad() {
        
        super.viewDidLoad()
        
    
        
        navigationItem.title = "English For Kids to Pronounce"
        collectionView?.backgroundColor = UIColor(red:0.93, green:0.93, blue:0.93, alpha:1.0)
        
      self.collectionView?.isPagingEnabled = true
       collectionView?.register(ListCell.self, forCellWithReuseIdentifier: listCellid)
        
        setupLeftAndRightArrow()
  

    }
  
    
    
    lazy var arrow_leftBtn: UIButton = {
        let btn = UIButton()
        btn.setImage(UIImage(named: "arrow_right"), for: .normal)
        btn.transform = btn.transform.rotated(by: CGFloat(Double.pi / 1))
        btn.layer.borderColor = UIColor.gray.cgColor
        btn.backgroundColor = UIColor.rgb(241, green: 224, blue: 216).withAlphaComponent(0.5)
        btn.addTarget(self, action: #selector(arrowLeftBtnClick), for: .touchUpInside)
        btn.translatesAutoresizingMaskIntoConstraints = false
        return btn
    }()
    
    @objc func arrowLeftBtnClick() {
        let collectionBounds = self.collectionView!.bounds
        let contentOffset = CGFloat(floor((self.collectionView!.contentOffset.x) - (collectionBounds.size.width)))
        self.moveToFrame(contentOffset: contentOffset)
    }
    
    lazy var arrowRight_bottomBtn: UIButton = {
        let btn = UIButton()
        btn.setImage(UIImage(named: "arrow_right"), for: .normal)
        btn.layer.borderColor = UIColor.gray.cgColor
        btn.backgroundColor = UIColor.rgb(241, green: 224, blue: 216).withAlphaComponent(0.5)
        btn.addTarget(self, action: #selector(arrowRightBtnClick), for: .touchUpInside)
        btn.translatesAutoresizingMaskIntoConstraints = false
        
        return btn
    }()
    
    @objc func arrowRightBtnClick() {
        let collectionBounds = self.collectionView!.bounds
        let contentOffset = CGFloat(floor((self.collectionView!.contentOffset.x) + (collectionBounds.size.width)))
        self.moveToFrame(contentOffset: contentOffset)
    }
    
    func moveToFrame(contentOffset : CGFloat) {
        let frame: CGRect = CGRect(x : contentOffset ,y : (self.collectionView!.contentOffset.y) ,width : (self.collectionView!.frame.width),height : (self.collectionView!.frame.height))
        self.collectionView!.scrollRectToVisible(frame, animated: false)
    }
    
    
    
    func setupLeftAndRightArrow() {
        
        arrow_leftBtn.layer.borderWidth = ViewSize.width / 200
        arrow_leftBtn.layer.cornerRadius = ViewSize.width / 16
        self.view.addSubview(arrow_leftBtn)
        arrowRight_bottomBtn.layer.borderWidth = ViewSize.width / 200
        arrowRight_bottomBtn.layer.cornerRadius = ViewSize.width / 16
        self.view.addSubview(arrowRight_bottomBtn)
        
        
        arrow_leftBtn.centerYAnchor.constraint(equalTo: self.view.centerYAnchor, constant: 0).isActive = true
        arrow_leftBtn.leftAnchor.constraint(equalTo: self.view.leftAnchor, constant: ViewSize.width / 10).isActive = true
        arrow_leftBtn.widthAnchor.constraint(equalToConstant: ViewSize.width / 8).isActive = true
        arrow_leftBtn.heightAnchor.constraint(equalToConstant: ViewSize.width / 8).isActive = true
        

        arrowRight_bottomBtn.centerYAnchor.constraint(equalTo: self.view.centerYAnchor, constant: 0).isActive = true
        arrowRight_bottomBtn.widthAnchor.constraint(equalToConstant: ViewSize.width / 8).isActive = true
        arrowRight_bottomBtn.heightAnchor.constraint(equalToConstant: ViewSize.width / 8).isActive = true
        arrowRight_bottomBtn.rightAnchor.constraint(equalTo: self.view.rightAnchor, constant: -(ViewSize.width / 10)).isActive = true
        

    }
    
    

    override func numberOfSections(in collectionView: UICollectionView) -> Int {
        return 1
    }
    
    override func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        return Category.animals.count
    }
    
    override func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        
        let cell = collectionView.dequeueReusableCell(withReuseIdentifier: listCellid, for: indexPath) as! ListCell
        cell.imageView.image = UIImage(named: Category.animals[indexPath.item])
        return cell
    }
    
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize {
        return CGSize(width: self.collectionView!.frame.width/6, height: self.collectionView!.frame.height)
    }
    
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, minimumLineSpacingForSectionAt section: Int) -> CGFloat {
        return 5
    }
    
    internal  override func collectionView(_ collectionView: UICollectionView, willDisplay cell: UICollectionViewCell, forItemAt indexPath: IndexPath) {
        // count here according cell showing in view
        //left button
        if (indexPath.item < 8){
            arrow_leftBtn.isHidden = true
        }else {
            arrow_leftBtn.isHidden = false
        }
        
        //for right button
        
        if (indexPath.item > Category.animals.count - 7){
               arrowRight_bottomBtn.isHidden = true
           }else {
               arrowRight_bottomBtn.isHidden = false
           }
    }
    
    
    override func viewWillTransition(to size: CGSize, with coordinator: UIViewControllerTransitionCoordinator) {
        super.viewWillTransition(to: size, with: coordinator)
        collectionView?.collectionViewLayout.invalidateLayout()
    }

}




