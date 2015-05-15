# Introduction

These are the coding conventions I adhere to when writing Ansible code. Michael De Haan will probably not be a fan of this. His point of view is that Ansible should be low entry, and coding rules heighten the barrier to entry. This is definitely a valid concern. Ansible's Yaml syntax is easy to understand and easy to write, so coding guidelines are unnecessary at first sight.

However, in a larger code base, consistency has its merits. "There is more than one way to do it," and if I do stuff different ways within the same role (or over several roles that are combined in a project), it will certainly confuse future me, and probably others that read my code.

So ever since starting to use Ansible, learning more about it, and acquiring experience in writing playbooks, I gathered a few 'best practices' that I will enumerate here. So, this is an opinionated list, and I'm not trying to impose it on anyone. I do hope it's of some value to someone, though, and feedback is greatly appreciated.

## File layout

- The project layout adheres to the [Ansible Playbook Best Practices](http://docs.ansible.com/playbooks_best_practices.html).
- All files have an appropriate extension, e.g. `.yml`, `.j2`.

    ```
    # bad
    group_vars/all
    templates/some_file.conf

    # good
    group_vars/all.yml
    templates/some_file.conf.j2
    ```
- All Yaml files start with a comment line with the file path relative to the Ansible configuration root directory, an optional comment on the purpose of the file, followed by the `---` marker

    ```Yaml
    # roles/httpd/tasks/main.yml
    # Main playbook of the httpd role
    ---
    ```

## Syntax

- Playbooks are written in valid Yaml instead of the default Ansible `key=value` notation. Ansible's `key=value` notation confuses text editors and really long lines (which is not uncommon) become harder to read.

    ```Yaml
    # bad
    - name: Install mod_ssl configuration file
      template: src=ssl.conf.j2 dest=/etc/httpd/conf.d/ssl.conf owner=root group=root setype=httpd_config_t mode='0644'
      notify: restart httpd
      tags: httpd

    # good
    - name: Install mod_ssl configuration file
      template:
        src: ssl.conf.j2
        dest: /etc/httpd/conf.d/ssl.conf
        owner: root
        group: root
        setype: httpd_config_t
        mode: '0644'
      notify: restart httpd
      tags: httpd
    ```