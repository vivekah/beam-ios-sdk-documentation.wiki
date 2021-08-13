# Impact Widget
The Impact Widget provides your users the ability to view personal and community based impact. As a dynamic widget, this view has 2 different states based on if a user has made donations or not. Impact is shown as progress bars, the user can see how far along the community or even themselves are towards reaching the end of their goal (i.e. funding a scholarship for an underserved child). 

## Full Screen Impact
### Setup

**1. Initialize the Impact flow & widget**
```
let flow: BKImpactFlow = .init()
flow.showFullImpact(from: self)
```

## Impact Summary
The summary includes an icon, header, subhead and button which configure themselves based on selection & transaction information. This button opens to the full screen impact widget. 

### Setup

**1. Initialize the impact widget & set a delegate**
```
let button = BKImpactView.new(type: BKImpactDisplayType = .classic, frame: CGRect, delegate: BKImpactViewDelegate) 
```

**2. Implement BKImpactDelegate** 
``` 
class ChainBeamImpactDelegate: BKImpactDelegate {
var baseViewController: UIViewController // This is the View Controller that will present the full screen BKImpactVC.

@optional
func didOpenBeamImpactVC() {
  // can override BKImpactVC presentation and present in the preferable manor
}

}
```
