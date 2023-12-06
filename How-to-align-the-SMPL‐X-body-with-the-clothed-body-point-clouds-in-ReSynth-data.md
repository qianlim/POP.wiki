In ReSynth dataset, we provide the SMPL-X body pose and shape parameters of the simulated bodies. If simply applying them to the SMPL-X model, the output body mesh will have a wrong scale and offset from the clothed body in the packed data. Something like this:

![image](https://github.com/qianlim/POP/assets/22825578/ae3090b8-6e69-4e87-9b73-0d53fc1bf23a)

### 3 Steps
are involved to get the body well-aligned with the packed data.
1. Use gendered SMPLX model — this solves the scale problem;
2. Specify ‘flat_hand_mean’ when loading SMPLX — this  makes the hand flat as in the clothed body ’scans’;
3. Pelvis align: translate all the vertices of the posed body so that the pelvis locates at origin.

### Concretely
- Suppose you’ve loaded a ReSynth subject with `body_shape` shape parameters, and a data frame with `body_pose` pose parameter.
- Instantiate gendered SMPLX model with `flat_hand_mean` arg
```
model = smplx.create(model_path=<your_smplx_path>, model_type="smplx", flat_hand_mean=True, gender="male")
```
- Forward pass of SMPLX, get the vertices and joints: 
```
out = model(betas=torch.tensor(betas[None]), body_pose=torch.tensor(body_pose[None]))
```
- subtract vertices by the position of the root joint: 
```python
pelvis = out.joints[0:1,0:1][None]
verts = out.vertices - pelvis.unsqueeze(1)
```
- Then compare these vertices with the scan_pc in the packed data frame.

You should get a well-aligned results, something like the image below:

![image](https://github.com/qianlim/POP/assets/22825578/8ec2e62c-0561-4ac8-80ec-ff625d5d39dc)


