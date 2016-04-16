    class pillar {
	class { '::pillar::config': }
	class { '::docker': }
	docker::image { 'coralproject/pillar':
	    ensure    => 'latest',
	    image_tag => 'latest'
	}
	docker::run { 'pillar':
	    image           => 'coralproject/pillar',
	    ports           => ['8080:8080'],
	    env_file        => ['/opt/pillar/env.cfg'],
	    pull_on_start   => true,
	    restart         => 'always',
	    subscribe       => [File['pillar.cfg']],
	}
    }