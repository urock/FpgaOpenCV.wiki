* main() _video_cmd.c_  
    * vlib_drm_get_module_type() _video.c_  
        * drm_module_from_string() _video.c_  
    * vlib_init() _video_cmd.c_  
        * get_entity_state() _mediactl_helper.c_ 
        * v4l2_hls_init() _mediactl_helper.c_
            * get_entity_devname()
                * media_device_new()
                * media_device_enumerate()
                * media_get_entity_by_name()
                * media_device_unref()
            * fd = open(subdev_name, O_RDWR);
            * filter_type_set_fd() _filter.c_
...
                 
