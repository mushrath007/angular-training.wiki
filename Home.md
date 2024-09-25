f

// Function to recursively search for 'Servicer' nodes
function getServicerNodes(node, selectedLocation) {
    let servicers = [];

    if (node.nodeType === 'Servicer' && node.children) {
        // Check if the selected location is part of the current node's children
        const hasSelectedLocation = node.children.some(child => child.name === selectedLocation);
        if (hasSelectedLocation) {
            servicers.push(node);
        }
    }

    // Recursively search in the children of the current node
    if (node.children) {
        node.children.forEach(child => {
            servicers = servicers.concat(getServicerNodes(child, selectedLocation));
        });
    }

    return servicers;
}

// Sample data (from your tree structure)
const treeData = {
  //... (Your tree structure)
};

// Selected location
const selectedLocation = "Client AWS2"; // Example of a location

// Get Servicer nodes for the selected location
const servicerNodes = getServicerNodes(treeData, selectedLocation);

console.log(servicerNodes);
