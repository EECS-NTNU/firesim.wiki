This page collects all the prerequisites and steps for setting up a local FireSim installation.

# FireSim 1.15.1

## Ubuntu 22.04 LTS / Linux Mint 21

Packages:
```
apt install device-tree-compiler build-essential wget m4 flex bison autoconf automake autotools-dev curl python3 libmpc-dev libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev libexpat-dev libgmp-dev libmpfr-dev libmpc-dev libglib2.0-dev libpixman-1-dev
```

Follow the instructions for installing anaconda at [https://docs.anaconda.com/anaconda/install/linux/](https://docs.anaconda.com/anaconda/install/linux/).

```

```
pip install conda-lock
conda install conda-lock
```

# FireSim 1.14.0

## Ubuntu 22.04 LTS / Linux Mint 21

Packages:
```
apt install device-tree-compiler build-essential wget m4 flex bison autoconf automake autotools-dev curl python3 libmpc-dev libmpfr-dev libgmp-dev gawk build-essential bison flex texinfo gperf libtool patchutils bc zlib1g-dev libexpat-dev libgmp-dev libmpfr-dev libmpc-dev libglib2.0-dev libpixman-1-dev
```

Since these distros come with gcc-11 by default we need to checkout a subrepository manually and apply a patch before we can build the setup. Note this must be done every time the setup is build, since the scripts will reset the repository after being done! (We could fork this repo for this fix, but meh...)
```
git submodule update --init sim/firesim-lib/src/main/cc/lib/elfutils
git -C sim/firesim-lib/src/main/cc/lib/elfutils reset --hard
git -C sim/firesim-lib/src/main/cc/lib/elfutils apply --ignore-whitespace <<EOF
diff --git a/libdw/libdw.h b/libdw/libdw.h
index e20961be..004c2f22 100644
--- a/libdw/libdw.h
+++ b/libdw/libdw.h
@@ -1058,7 +1058,7 @@ extern int dwarf_frame_cfa (Dwarf_Frame *frame, Dwarf_Op **ops, size_t *nops)
    expressions in the CFI, *OPS is an internal pointer that can be used as
    long as the Dwarf_CFI used to create FRAME remains alive.  */
 extern int dwarf_frame_register (Dwarf_Frame *frame, int regno,
-                                Dwarf_Op ops_mem[3],
+                                Dwarf_Op ops_mem[],
                                 Dwarf_Op **ops, size_t *nops)
   __nonnull_attribute__ (3, 4, 5);
 
diff --git a/libebl/libebl.h b/libebl/libebl.h
index 24922eb8..bbc1fd7d 100644
--- a/libebl/libebl.h
+++ b/libebl/libebl.h
@@ -251,7 +251,7 @@ extern ssize_t ebl_register_info (Ebl *ebl,
    Each of these is filled with the DWARF register number corresponding,
    or -1 if there is none.  Returns zero when the information is available.  */
 extern int ebl_syscall_abi (Ebl *ebl, int *sp, int *pc,
-                           int *callno, int args[6]);
+                           int *callno, int args[]);
 
 /* Supply the ABI-specified state of DWARF CFI before CIE initial programs.
 
EOF
```

Before running `build-setup.sh` make sure that the variable `RISCV` is unset and that *no* riscv toolchain is in your `PATH`.

FireSim 1.14.0 comes with sbt 1.5.5 which is compatible with openjdk-17 (not 18).


