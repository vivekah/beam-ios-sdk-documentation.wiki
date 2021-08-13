# Transaction Handling
The transaction handling portion of the SDK is not UI facing, however, the data processed informs the configuration of the widgets. That is if there is a current transaction, the choice widgets will show the current transaction information. 

Note: All transaction functions will return an invalid configuration error if the BKManager is not correctly set up. They will return an invalid user error if no user is currently registered.

## Create a new Transaction
This should be called whenever there is a new order. This can be updated as changes are made to the order information. 
```
public func beginTransaction(at storeID: Int?, spend: CGFloat?, _ completion: ((BeamKit. BKChooseNonprofitViewType?, BeamKit.BeamError) -> Void)? = nil)
```
## Update current Transaction
```
public func updateCurrentTransaction(at storeID: Int?, spend: CGFloat?, _ completion: ((BeamKit. BKChooseNonprofitViewType?, BeamKit.BeamError) -> Void)? = nil)
```
## Complete Transaction
This is called when a user has completed the transaction & paid. It will return a transactionID which should be then associated on the backend with the transaction in the brand’s db. This will enable cancelling transactions later if needed. 

```
public func completeCurrentTransaction(_ completion: ((Int?, BeamKit.BeamError) -> Void)? = nil)
```

## Cancel Transaction
Call this with the transaction ID returned by completeCurrentTransaction if a transaction ever needs to be cancelled/removed. If called without a transaction ID, it cancels the current, non-completed transaction. 
```
public func cancelTransaction(id: Int?, _ completion: ((BeamKit.BeamError) -> Void)? = nil)
```

