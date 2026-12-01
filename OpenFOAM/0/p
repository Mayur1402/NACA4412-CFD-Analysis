/*--------------------------------*- C++ -*----------------------------------*\
  =========                 |
  \\      /  F ield         | OpenFOAM: The Open Source CFD Toolbox
   \\    /   O peration     | Website:  https://openfoam.org
    \\  /    A nd           | Version:  13
     \\/     M anipulation  |
\*---------------------------------------------------------------------------*/
FoamFile
{
    format      ascii;
    class       volScalarField;
    object      p;
}
// * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * //

dimensions      [0 2 -2 0 0 0 0];

internalField   uniform 0;

boundaryField
{
    in
{
    type zeroGradient;
}

out
{
    type fixedValue;
    value uniform 0;
}

top
{
    type zeroGradient;
}

bottom
{
    type zeroGradient;
}

circle
{
    type zeroGradient;
}

frontback
{
    type empty;
}

}

// ************************************************************************* //
