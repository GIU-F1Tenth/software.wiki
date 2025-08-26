# Software Testing & Debugging

## Testing Methods
1. **Unit Testing**: Validate individual functions and modules in isolation.
2. **Integration Testing**: Ensure components work together (e.g., sensor + control loop).
3. **Simulation Testing**: Use ROS simulation environments before hardware deployment.
4. **Hardware Testing**: Test on the actual vehicle.

## Debugging Tips
- Use `rospy.loginfo()` and `rospy.logwarn()` for logging.
- For Python, use `pdb` or breakpoints in VS Code.
- For ROS, check topics with: rostopic echo /topic_name
- Record bag files for replay: rosbag record -O test_run.bag /topic1 /topic2

## Pre-Merge Checklist
- [ ] Code compiles without errors.
- [ ] Unit tests pass.
- [ ] No new ROS warnings.
- [ ] Documentation updated if needed.

---
[← Coding Style & Best Practices](Coding-Style-and-Best-Practices) | [Next → License & Open Source](License-and-Open-Source)
