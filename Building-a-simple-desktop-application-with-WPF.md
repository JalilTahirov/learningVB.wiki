### WPF - windows presentation foundation  
         is built from two files 
         
1.  XAML language stands for Extesible Application Markup Language
2.  Other is Visual basic  (code behind file)

`Class MainWindow   
    Private sub MyButton_Click(sender As Object, e As RoutedEventArgs) Handles MyButton.Click
        Dim enteredValue As String = MyTextBox.Text
        enteredValue = "You typed: " + enteredValue
        MyLabel.Content = enteredValue
    End sub
End Class`










  
  
