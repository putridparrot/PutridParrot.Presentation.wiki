# Getting Started

## What is the purpose of the PutridParrot.Presentation.Core?

PutridParrot.Presentation.Core has been designed primarily for non-visual code which is used to support
visual code. Whilst the library is not aimed at a particular UI technology, it's based upon 
the requirements for implementing WPF/UWP/Xamarin Forms type applications.

The MVVM pattern is implemented in layers, from the most basic, supporting INotifyPropertyChanged
through to implementations which add backing stores, data error information, validation etc.

## ViewModel

Often we find ourselves writing a lot of plumbing code for our MVVM classes. The idea of the 
PutridParrot.Presentation.Core reduces this plumbing that the use needs to add to a minimum, using 
attributes where possible to tell the ViewModel class what to do on validation of input.