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
