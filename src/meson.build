a770le_gpu_top_sources = [
  'main.c',
  'a770le_gpu_top-application.c',
  'a770le_gpu_top-window.c',
]

a770le_gpu_top_deps = [
  dependency('gtk4'),
  dependency('libadwaita-1'),
]

a770le_gpu_top_sources += gnome.compile_resources('a770le_gpu_top-resources',
  'a770le_gpu_top.gresource.xml',
  c_name: 'a770le_gpu_top'
)

executable('a770le_gpu_top', a770le_gpu_top_sources,
  dependencies: a770le_gpu_top_deps,
       install: true,
)
