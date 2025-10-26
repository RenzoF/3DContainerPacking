# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a C# library implementing 3D container packing (3D bin packing) algorithms. The primary algorithm is EB-AFIT, originally developed by Erhan Baltacıoğlu at the U.S. Air Force Institute of Technology in 2001. The algorithm supports full item rotation and provides excellent runtime performance and container utilization.

Published as a NuGet package: `CromulentBisgetti.ContainerPacking`

## Solution Structure

The solution consists of three projects located in `src/`:

1. **CromulentBisgetti.ContainerPacking** (.NET Standard 2.0)
   - Core library with packing algorithms and entities
   - Entry point: `PackingService.Pack()` method
   - Published as NuGet package

2. **CromulentBisgetti.ContainerPackingTests** (.NET Core 2.1)
   - MSTest unit tests
   - Contains 700 reference tests from ORLibrary dataset
   - Test data embedded as resource: `DataFiles/ORLibrary.txt`

3. **CromulentBisgetti.DemoApp** (ASP.NET Core 2.1)
   - Demo web application with WebAPI controller
   - WebGL visualization for viewing packing results
   - Not required for library development

## Build and Test Commands

All commands should be run from the `src/` directory:

```bash
# Build the entire solution
dotnet build CromulentBisgetti.ContainerPacking.sln

# Build a specific project
dotnet build CromulentBisgetti.ContainerPacking/CromulentBisgetti.ContainerPacking.csproj
dotnet build CromulentBisgetti.ContainerPackingTests/CromulentBisgetti.ContainerPackingTests.csproj

# Run all tests
dotnet test CromulentBisgetti.ContainerPacking.sln

# Run tests for specific project
dotnet test CromulentBisgetti.ContainerPackingTests/CromulentBisgetti.ContainerPackingTests.csproj

# Run demo app
cd CromulentBisgetti.DemoApp
dotnet run
```

## Architecture

### Core Components

**PackingService** (`PackingService.cs`)
- Static service class providing the main `Pack()` method
- Handles parallel execution across multiple containers and algorithms
- Calculates packing metrics (volume utilization, pack time)

**IPackingAlgorithm** (`Algorithms/IPackingAlgorithm.cs`)
- Interface that all packing algorithms must implement
- Single method: `Run(Container container, List<Item> items)`

**EB_AFIT** (`Algorithms/EB_AFIT.cs`)
- Primary packing algorithm implementation
- Complex algorithm with multiple internal methods for layer generation and box fitting
- Note: Has side effects on the items list, which is why `Pack()` clones items for parallel execution

**Entity Classes** (`Entities/`)
- `Container`: Defines container dimensions (Length, Width, Height)
- `Item`: Defines item dimensions (Dim1, Dim2, Dim3) and Quantity
- `ContainerPackingResult`: Top-level result containing container ID and algorithm results
- `AlgorithmPackingResult`: Algorithm-specific results with packed/unpacked items, metrics, and pack time

### Parallel Processing Pattern

The `Pack()` method uses nested `Parallel.ForEach` loops:
1. Outer loop iterates over containers
2. Inner loop iterates over algorithm IDs
3. Item list is cloned for each algorithm execution to prevent parallel interference
4. Results are synchronized using locks when added to shared collections

### Key Metrics Calculated

- **PercentContainerVolumePacked**: (Packed item volume / Container volume) × 100
- **PercentItemVolumePacked**: (Packed item volume / Total item volume) × 100
- **PackTimeInMilliseconds**: Algorithm execution time

## Testing

The test suite validates against 700 standard reference tests from the ORLibrary dataset. Each test verifies:
1. Total item count (packed + unpacked)
2. Number of successfully packed items
3. Percent container volume packed (with acceptable rounding tolerance)
4. Percent item volume packed

Test counter can be adjusted in `ContainerPackingTests.cs:29` for development (currently set to 700).

## Important Implementation Notes

- The EB-AFIT algorithm modifies items during execution (side effects), requiring list cloning in parallel scenarios
- Item coordinates and dimensions in results indicate exact pack positions and orientations
- Items are returned in pack order in the `PackedItems` list
- For serial container processing (e.g., UI updates), call `Pack()` once per container
- Algorithm type IDs are defined in `AlgorithmType` enum (currently only `EB_AFIT`)
