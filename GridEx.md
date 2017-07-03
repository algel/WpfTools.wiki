# Properties

## RowDefinitionsScript  
### Examples:  
"Auto"  
Equals to  
`<Grid.RowDefinitions>  
   <RowDefinition Height="Auto"/>  
</Grid.RowDefinitions>`  

"Auto GroupName"  
Equals to  
`<Grid.RowDefinitions>  
   <RowDefinition Height="Auto" SharedSizeGroup="GroupName"/>  
</Grid.RowDefinitions>`  

"50 \* 150"  
Equals to  
`<Grid.RowDefinitions>
    <RowDefinition MinWidth="50" Width="*" MaxWidth="150"/>
</Grid.RowDefinitions>​`  

"50 \* 150 Labels"  
Equals to  
`<Grid.RowDefinitions>
    <RowDefinition MinWidth="50" Width="*" MaxWidth="150" SharedSizeGroup="Labels"/>
</Grid.RowDefinitions>​`  

"Auto;Auto;\*" or "[2]Auto;\*"  
Equals to  
`<Grid.RowDefinitions>
    <RowDefinition Width="Auto"/>
    <RowDefinition Width="Auto"/>
    <RowDefinition Width="*"/>
</Grid.RowDefinitions>`