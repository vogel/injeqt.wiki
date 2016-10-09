## Downloading for (x)Ubuntu

To get Injeqt 1.1 for (x)Ubuntu you just need to execute few `apt-get` commands:

    sudo add-apt-repository ppa:mati75/kadu-devel
    sudo apt-get update
    sudo apt-get install libinjeqt1 lissinjeqt-dev

## Including using CMake

After Injeqt is installed it can be added to project that uses CMake build system:

    find_package (PkgConfig)
    pkg_check_modules (INJEQT REQUIRED injeqt>=1.1)
    include_directories (${INJEQT_INCLUDEDIR})
    link_directories (${INJEQT_LIBRARY_DIRS})
    target_link_libraries (${target_name} LINK_PRIVATE ${INJEQT_LIBRARIES})

