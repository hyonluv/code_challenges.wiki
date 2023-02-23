# PowerShell scripts 



### # Run the lshw command and save the output to a variable
$lshwOutput = lshw

# Define a function to extract information from the output based on the tag and attribute names
function GetLshwInfo($tag, $attribute) {
    # Split the output into lines
    $lines = $lshwOutput -split "`n"
    # Find the lines that contain the specified tag and attribute names
    $matchingLines = $lines | Where-Object { $_ -match "^$tag.*$attribute" }
    # Extract the attribute values from the matching lines
    $attributeValues = $matchingLines | ForEach-Object {
        $line = $_
        if ($line -match "^$tag.*$attribute:\s*(.*)$") {
            $matches[1]
        }
    }
    # Join the attribute values into a single string and return it
    $attributeValues -join '; '
}

# Get CPU information
$cpuVendor = GetLshwInfo "cpu" "vendor"
$cpuProduct = GetLshwInfo "cpu" "product"
$cpuPhysicalId = GetLshwInfo "cpu" "physical id"
$cpuBusInfo = GetLshwInfo "cpu" "bus info"
$cpuWidth = GetLshwInfo "cpu" "width"

# Get RAM information
$ramSize = GetLshwInfo "memory" "size"

# Get display adapter information
$displayVendor = GetLshwInfo "display" "vendor"
$displayProduct = GetLshwInfo "display" "product"
$displayPhysicalId = GetLshwInfo "display" "physical id"
$displayBusInfo = GetLshwInfo "display" "bus info"
$displayWidth = GetLshwInfo "display" "width"
$displayClock = GetLshwInfo "display" "clock"
$displayCapabilities = GetLshwInfo "display" "capabilities"
$displayConfiguration = GetLshwInfo "display" "configuration"
$displayResources = GetLshwInfo "display" "resources"

# Get network adapter information
$networkDescription = GetLshwInfo "network" "description"
$networkVendor = GetLshwInfo "network" "vendor"
$networkPhysicalId = GetLshwInfo "network" "physical id"
$networkBusInfo = GetLshwInfo "network" "bus info"
$networkLogicalName = GetLshwInfo "network" "logical name"
$networkVersion = GetLshwInfo "network" "version"
$networkSerial = GetLshwInfo "network" "serial"
$networkSize = GetLshwInfo "network" "size"
$networkCapacity = GetLshwInfo "network" "capacity"
$networkWidth = GetLshwInfo "network" "width"
$networkClock = GetLshwInfo "network" "clock"
$networkCapabilities = GetLshwInfo "network" "capabilities"
$networkConfiguration = GetLshwInfo "network" "configuration"
$networkResources = GetLshwInfo "network" "resources"

# Output the results
Write-Host "CPU: Vendor=$cpuVendor, Product=$cpuProduct, Physical ID=$cpuPhysicalId, Bus info=$cpuBusInfo, Width=$cpuWidth"
Write-Host "RAM: Size=$ramSize"
Write-Host "Display adapter: Description=$displayDescription, Vendor=$
