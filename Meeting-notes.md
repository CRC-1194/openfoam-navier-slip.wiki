[OpenFOAM Online Source Code Documentation](https://www.openfoam.com/documentation/guides/latest/doc/)

# Meeting 2022 10 31 

## Analytic solution

- Houssem: [Navier-Slip alternative in OpenFOAM](https://www.degruyter.com/document/doi/10.1515/polyeng-2018-0343/html), partialSlip, Dirk's NavierSlip, **what is the difference**? Please document + insert this into Overleaf, we can discuss.  
 
- Houssem&Mathis: ODE derivation for rotating rheometer that shows the impact of $\nabla \mathbf{v}$ in the Navier-Slip BC.

- Houssem: eigenvalues in the analytical model 

## NavierSlip with Rotating Velocity

- Houssem: update your fork repository, pull from your fork's main to get the new foamSetRotationalVelocity applicatoin, use the application to set rotational velocity for the BC field values. Check applications/foamSetRotationalVelocity/foamSetRotationalVelocity.C for documentation on how to use it. Use Slack if questions arise. 

## Postprocessing - are we using enough cells in Z-axis direction?

- Houssem: set up sample line in the z-direction and inform Tomislav for the Jupyter Notebook plot with markers. 

## Parameter Studies

- Houssem: vary slip length to see the influence on the torque. 

- Houssem: [PyFoam](https://github.com/CRC-1194/zinf)

# Meeting 2022 10 18 

- [gmsh as alternative for the axissymmetric mesh generation](https://youtu.be/TN7CDvfZsH8)
- Tomislav, Houssem: partial slip / Navier Slip on a rotating wall with a prescribed rotational velocity. Read about the Navier Slip in Dirk's thesis and figure out how to use Navier Slip with rotational velocity. 
- Houssem: Get the Ph.D. thesis from Tobias Corneli (TUPrints) 
- Does the arc have influence on the accuracy of the wedge discretization in OpenFOAM? Houssem: gather info on the wedge in OpenFOAM (User Guide, or other stuff), link everything here. 

    Arc has almost no influence on the simulation, since we compute only 2°
    more infos on wedge https://www.openfoam.com/documentation/user-guide/4-mesh-generation-and-conversion/4.2-boundaries

- Investigate the refinement ratio in blockMesh - what was done by Xiaoyu, what can we do in blockMesh?

   mesh refinement with  simpleGrading or edgeGrading https://www.openfoam.com/documentation/user-guide/4-mesh-generation-and-conversion/4.3-mesh-generation-with-the-blockmesh-utility
  
- Can we use anti-symmetry for the rotating plate to halve the number of cells. 

   yes, but only if v_top=-v_buttom

- Understand and document partialSlip in OpenFOAM and compare to Navier Slip from Dirk Gründing (PhD on TUPrints).
- Engauge digitizer for scanning results from publications.

# Meeting 2022 10 14

Houssem: recover the project status

1. github.com username from Mathis and Houssem (send per email to Tomislav)
2. Install all prerequisites. 
3. Run a single case with partialSlip BC available in OpenFOAM using a very coarse mesh resolution.
4. Analyze the the Jupyter notebook and compare the analytical solution implementation with the article. Document the running and post-processing in the study's README.md. It can happen that the Jupyter notebook only runs with a complete parameter study, in that case, switch to the next point.
5. Run a parameter variation with the varying height using a coarse mesh resolution and post-process the study in the Jupyter notebook. Document the parameter variation setup and post-processing in the study's README.md.

Right now we are using [partialSlip](https://www.openfoam.com/documentation/guides/latest/api/classFoam_1_1partialSlipFvPatchField.html#details) BC from OpenFOAM, Dirk told me there is a difference w.r.t. his NavierSlip - **first run the study with partialSlip**. 

**TODOS**

* Tomislav: send papers to Mathis and Houssem (FST + Alternative analytic solution)

## Mesh generation 

- Clone a repository on the workstation and generate the study and the meshes there, then rsync the git repository into a duplicate openfoam-navier-slip-meshes and use symbolic links for the mesh. 
