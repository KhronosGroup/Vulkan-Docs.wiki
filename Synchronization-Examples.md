Synchronization in Vulkan can be confusing. It takes a lot of time to understand, and even then it's easy to trip up on small details. Most common use of Vulkan synchronization can be boiled down to a handful of use cases though, and this page lists a number of examples. May expand this in future to include other questions about synchronization.

Note that examples are usually expressed as a pipeline barrier, but events or subpass dependencies can be used similarly.

# Compute to Compute Dependencies

##### First dispatch writes to a storage buffer, second dispatch reads from that storage buffer.

```
vkCmdDispatch(...);

VkMemoryBarrier memoryBarrier = {
  ...
  .srcAccessMask = VK_ACCESS_SHADER_WRITE_BIT,
  .dstAccessMask = VK_ACCESS_SHADER_READ_BIT };

vkCmdPipelineBarrier(
    ...
    COMPUTE_SHADER, // srcStageMask
    COMPUTE_SHADER, // dstStageMask
    1,              // memoryBarrierCount
    &memoryBarrier, // pMemoryBarriers
    ...);
    
vkCmdDispatch(...);
```
