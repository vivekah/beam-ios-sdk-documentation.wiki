# Nonprofit Widget
The Nonprofit Widget provides users the ability to choose how they’d like the carbon footprint associated with their purchase to be offset from a set of different carbon offset initiatives. They're also able to make changes to a previous selection and support a different initiative. In order to integrate this widget successfully, view the steps outlined below.

## Nonprofit Widget Full
### Setup

**1. Initialize the nonprofit choice widget & set a delegate**
```
let widget = BKChooseNonprofitVC.new() 
widget.delegate = ChainBeamChoiceDelegate
```
Note: Initialization of BKChooseVC will throw an invalid configuration error if there is no BKManager initialized. It will throw an invalid user error if there is no registered user. It will return nil if there is no active transaction.

**2. Implement BKChooseNonprofitViewDelegate** 
``` 
class ChainBeamChoiceDelegate: BKChooseNonprofitViewDelegate {
func didDismiss() {
   // dismiss full screen 
}
```

## Nonprofit Widget Compact
The widget includes an icon, header and subhead which configure themselves based on selection & transaction handling. This button opens to the Nonprofit Widget Full. 

### Setup

**1. Initialize the nonprofit widget & set a delegate**
```
let button: BKTransactionView = .init(type: .leftImage) 
button.delegate = ChainBeamChoiceDelegate
```
Note: Initialization of BKTransactionView will throw an invalid configuration error if there is no BKManager initialized. It will throw an invalid user error if there is no registered user.

**2. Implement BKTransactionViewDelegate** 
``` 
class ChainBeamChoiceDelegate: BKTransactionViewDelegate {

func didToggleMatch(on: Bool, amount: CGFloat) // only for brands using the match feature ( a user can match the brand's donation )

var baseViewController: UIViewController // This is the View Controller that will present the full screen BKChooseVC.
}
```
### Transaction Dependency

Note: Must call begin transaction before showing either nonprofit widget. See [Transaction Handling](https://github.com/vivekah/ios-sample-app/wiki/Transaction-Handling) to set up a new transaction.