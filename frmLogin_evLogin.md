# frmLogin ➞ evLogin()

evLogin Subroutine Documentation

------

A breakdown of code in the subroutine.

```vb
Sub evLogin() 'Make the new sub

  Dim usernameLine As String 'Declare variable to store username
  Dim passwordLine As String 'Declare variable to store password
  Dim privilegeLine As String 'Declare variable to store privelige of user

  Dim errorLevel As Integer = 0
  Dim loginPass As Integer = 0

  Using fileRead As New StreamReader(userStorePath, True) 'Open the user store file
    While True 'Loop forever
      usernameLine = fileRead.ReadLine() 'Read the first line of the file (username)

      If usernameLine Is Nothing Then 'If what we just read was nothing (end of file):
        Exit While 'Exit the loop
      Else 'Otherwise,
        usernameLine = Decrypt(usernameLine) 'Decrypt the username which we just read in.
      End If 'End the if statement

      passwordLine = Decrypt(fileRead.ReadLine()) 'Read in the password line and decrypt.
      privilegeLine = Decrypt(fileRead.ReadLine()) 'Read in the privilege line and decrypt.

			'If the username we read from the file matches the username that was entered
      If usernameLine = txtUser.Text Then 
        'Set errorlevel to 0. This was old code and actually doesn't logically work.
        errorLevel = 0 
        'If the password we read from the file matches the password that was entered
        If passwordLine = txtPass.Text Then
          loginPass = 1 'Set the variable loginPass to equal 1 (originally 0)
          errorLevel = 0 'Set errorlevel to equal 0.
					'Set the currently logged in user to what we just validated.
          loggedInUser = txtUser.Text 
          'Set the currently logged in prevelige to what we just validated.
          loggedInPrivilege = privilegeLine
          frmMainMenu.Show() 'Show the main menu.
          Me.Hide() 'Hide the login form.
        Else 'If the password doesn't match
          errorLevel = 2 'Set errorLevel to 2 and continue.
        End If 'End the password check conditional
      Else 'If the username doesn't match
        errorLevel = 1 'Set errorLevel to 1 and continue.
      End If 'End the username check conditional
    End While 'End the while loop and run again.
  End Using 'Finish using the StreamReader and close the file.

'Display errors based on what was set during the login attempts. These aren't working properly and can be ignored.
  If loginPass = 0 Then 
    If errorLevel = 1 Then 
      MsgBox("Username not Recognized.") 
    ElseIf errorLevel = 2 Then
      MsgBox("Username and Password do not Match.")
    End If
  End If
End Sub 
```



Links to other code pieces.

['Using fileread As New StreamReader(userStorePath, True)' ➞ frmLogin.vb]()

['usernameLine = Decrypt(usernameLine)' ➞ crypto.vb]()

TODO: Give these links