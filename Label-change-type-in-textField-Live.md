 
        func textField(_ textField: UITextField, shouldChangeCharactersIn range: NSRange, replacementString string: String) -> Bool {
        quoteLabel.text = quoteTextField.text
        return true
    }