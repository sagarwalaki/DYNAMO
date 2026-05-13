# Civil 3D Pressure Pipe Clash Diversion

This Python script is designed to be used within a Python Node in Dynamo for Civil 3D. It automates the process of detecting clashes between pressure pipes and gravity networks and generates a 3D trapezoidal diversion path to resolve the clash.

## Features implemented according to the logic flow:
1. **Read Networks**: Extacts pressure, gravity, and structure data (mock implementation ready for API hookup).
2. **Detect Clash**: Identifies intersections and requisite clearance points.
3. **Identify Clash Point & Calculate Clearance**: Identifies the exact point to avoid.
4. **Extract Centerline**: Gets the pressure pipe's alignment.
5. **Generate Diversion Path**: Uses a trapezoidal method to build an avoidance route (supports Left, Right, Up, Down).
6. **Validate Space**: Checks potential routes against required clearances.
7. **Select Best Route**: Chooses the optimal path.
8. **Convert to Network**: Generates 3D segments, assigns original layers, and validates the new placement.
9. **Add Fittings**: Inserts required bends (e.g., 45-degree bends) between segments.
10. **Final Validation**: Verifies the new route does not create secondary clashes.

## How to Use in Dynamo for Civil 3D
1. Open Civil 3D and launch Dynamo.
2. Add a **Python Script** node to your graph.
3. Wire your Pressure Network and Gravity Network elements into the `IN[0]` and `IN[1]` ports.
4. Copy the contents of `Civil3D_Clash_Diversion.py` into the Python Script node.
5. Uncomment the `clr.AddReference` and import statements at the top of the file to enable real Civil 3D API calls.
6. Replace the mock data extraction loops in the script with unwrapping logic for your Dynamo elements.
7. The node will output the newly generated pressure pipe segments, fittings, and a clash resolution report.

## Future Enhancements
- Hook up proper Solid3D interference checking for exact volumetric clash detection.
- Allow user-defined dictionaries for standard bend angles and part catalogs.
- AI/Rule-based optimization integration for complex multi-utility corridors.
