If you use NixOS you can run `nix-shell` to build the project:

```nix
with import <nixpkgs>{};
stdenv.mkDerivation {
  name = "pg_listen";
  buildInputs = [ clang pkgconfig libpqxx ];
  shellHook = "make && exit";
}
```