# network structure
- backbone network: resnet, vgg, mobilenet
- transform network: psp
- upsample network: duc, bilinear

# transform network
- input image H x W --(backbone network)--> feature map H/2^k x W/2^k. by default k=3
- feature map x --(psp pool paths)--> feature map list  --(concat)--> psp feature map
```
output_slices = [x]
for module in self.pool_paths:
    x = module(psp_x)
    output_slices.append(x)
return torch.cat(output_slices, dim=1)
```
- psp feature map --(upsample)--> classification result