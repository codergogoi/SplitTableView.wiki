Welcome to the SplitTableView wiki!

Split tableView is an example of presenting two tableView data in same view controller with user interaction animation.In this example, I have used UiView Animations and playing with constraints to make it more user intuitive and seamless experience. I hope this piece of code can help someone to build some awesome functionality. Happy coding :)

The technique of achieving table view resize on swipe functionality is as follows.

`@objc func swipePerform(_ sender: UIPanGestureRecognizer){
        
        let velocity = sender.velocity(in: self.nestedView)
 
         if sender.state == .changed {
            let translate = sender.translation(in: self.nestedView)
            UIView.animate(withDuration: 0.5) {
                DispatchQueue.main.async {
                   let xPos = translate.x
                  
                    if xPos > self.minSwipeValue && xPos < self.maxSwipeValue {
                        self.widthConst.constant = translate.x;
                        
                    }
                }
            }
        
         }else if sender.state == .ended{
            
            DispatchQueue.main.async {
            
                if velocity.x > 0 { // right
                     self.widthConst.constant = self.maxSwipeValue;
                     self.view.commitAnimation()
                }else{ // left
                     self.widthConst.constant = self.minSwipeValue;
                     self.view.commitAnimation()
                }
            }
            
         }else{
            sender.setTranslation(CGPoint(x: self.onwardTableView.frame.size.width, y:0), in: self.nestedView)

         }
        
    }
    
    
    func performSlideFlip(_ isLeft: Bool){
        
        DispatchQueue.main.async {
            
            if isLeft { // right
                
                self.widthConst.constant = self.maxSwipeValue;
                self.view.commitAnimation()
                
            }else{ // left
                
                self.widthConst.constant = self.minSwipeValue;
                self.view.commitAnimation()
                
            }
        }
        
        
    }`


![First Look!](http://jayantagogoi.com/coder_git/split_tableview.jpg)