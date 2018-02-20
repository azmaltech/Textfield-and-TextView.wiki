put textColor to lightGray, next add UITextViewDelegate

    func textViewDidBeginEditing(_ textView: UITextView) {
        if textView.textColor == UIColor.lightGray {
            textView.text = nil
            textView.textColor = UIColor.black
        }
    }
    
    func textViewDidEndEditing(_ textView: UITextView) {
        if textView.text.isEmpty {
            textView.text = HomeViewController.WRITE_SOMETHING_EN
            textView.textColor = UIColor.lightGray
        }
    }

