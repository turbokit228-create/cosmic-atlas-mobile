extends Node3D

var camera: Camera3D
var sun: MeshInstance3D
var planets: Array[Node3D] = []

func _ready():
    create_space()
    create_sun()
    create_planets()
    create_camera()

func create_space():
    var env = WorldEnvironment.new()
    var environment = Environment.new()
    environment.background_mode = Environment.BG_SKY
    environment.background_color = Color(0.001, 0.002, 0.015)
    env.environment = environment
    add_child(env)

    var rng = RandomNumberGenerator.new()
    rng.randomize()

    var stars = MultiMesh.new()
    stars.transform_format = MultiMesh.TRANSFORM_3D
    stars.mesh = SphereMesh.new()
    stars.mesh.radius = 0.035
    stars.mesh.height = 0.07
    stars.instance_count = 1200

    var star_field = MultiMeshInstance3D.new()
    star_field.multimesh = stars
    add_child(star_field)

    for i in range(1200):
        var pos = Vector3(
            rng.randf_range(-100, 100),
            rng.randf_range(-100, 100),
            rng.randf_range(-100, 100)
        )
        stars.set_instance_transform(i, Transform3D(Basis.IDENTITY, pos))

func create_sun():
    sun = MeshInstance3D.new()
    var sphere = SphereMesh.new()
    sphere.radius = 5.0
    sphere.height = 10.0
    sun.mesh = sphere

    var material = StandardMaterial3D.new()
    material.albedo_color = Color(1.0, 0.55, 0.08)
    material.emission_enabled = true
    material.emission = Color(1.0, 0.35, 0.03)
    material.emission_energy_multiplier = 2.0
    sun.material_override = material
    add_child(sun)

func create_planets():
    var sizes = [1.0, 1.5, 0.8, 2.0, 1.7]
    var colors = [
        Color(0.3, 0.5, 1.0),
        Color(0.8, 0.5, 0.2),
        Color(0.7, 0.7, 0.65),
        Color(0.9, 0.3, 0.15),
        Color(0.8, 0.7, 0.5)
    ]

    for i in range(5):
        var planet = MeshInstance3D.new()
        var sphere = SphereMesh.new()
        sphere.radius = sizes[i]
        sphere.height = sizes[i] * 2.0
        planet.mesh = sphere
        planet.position = Vector3(10 + i * 7, 0, 0)

        var material = StandardMaterial3D.new()
        material.albedo_color = colors[i]
        planet.material_override = material

        add_child(planet)
        planets.append(planet)

func create_camera():
    camera = Camera3D.new()
    camera.position = Vector3(0, 12, 35)
    camera.look_at(Vector3.ZERO)
    add_child(camera)
    camera.current = true

func _process(delta):
    sun.rotate_y(delta * 0.1)

    for i in range(planets.size()):
        planets[i].rotate_y(delta * 0.4)
