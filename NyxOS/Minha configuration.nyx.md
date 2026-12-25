Edit this configuration file to define what should be installed on
your system. Help is available in the configuration.nix(5) man page, on
 https://search.nixos.org/options and in the NixOS manual (`nixos-help`).
# abaixo esta toda minha configuração do arquivo configuration.nyx:

## para atualizar: sudo nixos-rebuild switch

Copie e cole no arquivo configuration.nix, tudo que esta a baixo.
``` nyx                                                                                   
{ config, lib, pkgs, ... }:

let
  spicetify-nix = import (builtins.fetchTarball {
    url = "https://github.com/Gerg-L/spicetify-nix/archive/master.tar.gz";
  }) {
    pkgs = import <nixpkgs> { config.allowUnfree = true; };
  };
in
{
  imports =
    [ # Include the results of the hardware scan.
      ./hardware-configuration.nix
      spicetify-nix.nixosModules.spicetify
    ];


#para quando o spicity tiver na verção 2.4 ou 2.45
# programs.spicetify = {
  #  enable = true;
   # theme = spicetify-nix.packages.themes.hazy;
    #enabledExtensions = with spicetify-nix.packages.extensions; [
   #  adblock
   # hidePodcasts
  #  shuffle
 #   fullAppDisplay
 #   loopyLoop
 #   ];
 #   enabledCustomApps = with spicetify-nix.packages.apps; [
  #  newReleases
  #  ];
 # };
  

 # para fazer o loopyloop funcionar em quanto ta desatualizado
  programs.spicetify = {
    enable = true;
    #theme = spicetify-nix.packages.themes.nord;
    enabledExtensions = with spicetify-nix.packages.extensions; [
      adblock
      hidePodcasts
      shuffle
      fullAppDisplay
      # loopyLoop removido daqui — a versão empacotada tá quebrada
	     (let
	  loopyLoopFixed = pkgs.fetchFromGitHub {
	    owner = "tieukhanhpro99";
	    repo = "loopyloopforspicetify";
	    rev = "main";
	    hash = "sha256-981SqmWFwZkU9rz71n4gCHXE/rZyiMvAi3gTDOKZXnY=";
	  };
	in {
	  src = loopyLoopFixed;
	  name = "loopyLoop.js";
	})
    ];
    enabledCustomApps = with spicetify-nix.packages.apps; [
      newReleases
    ];
};

  # Use the GRUB 2 boot loader.
  # Use provided UUIDs instead of blkid probing (required for btrfs subvolumes)
  boot.loader.grub = {
    enable = true;
    device = "/dev/sda";
    useOSProber = true;
    fsIdentifier = "provided";
    theme = pkgs.sleek-grub-theme.override {
	  withStyle = "dark";
	  withBanner = "NixOS do Cadu";
	};
  };

  boot.loader.grub.gfxmodeBios = "1920x1080,auto"; # ajuste pra resolução da sua tela
  
  
  
  powerManagement.cpuFreqGovernor = "performance";

  networking.hostName = "nixos"; # Define your hostname.
  # networking.wireless.enable = true;  # Enables wireless support via wpa_supplicant.

  # Configure network proxy if necessary
  # networking.proxy.default = "http://user:password@proxy:port/";
  # networking.proxy.noProxy = "127.0.0.1,localhost,internal.domain";

  # Enable networking
  networking.networkmanager.enable = true;

  # Set your time zone.
  time.timeZone = "America/Fortaleza";

  # Select internationalisation properties.
  i18n.defaultLocale = "pt_BR.UTF-8";

  i18n.extraLocaleSettings = {
    LC_ADDRESS = "pt_BR.UTF-8";
    LC_IDENTIFICATION = "pt_BR.UTF-8";
    LC_MEASUREMENT = "pt_BR.UTF-8";
    LC_MONETARY = "pt_BR.UTF-8";
    LC_NAME = "pt_BR.UTF-8";
    LC_NUMERIC = "pt_BR.UTF-8";
    LC_PAPER = "pt_BR.UTF-8";
    LC_TELEPHONE = "pt_BR.UTF-8";
    LC_TIME = "pt_BR.UTF-8";
  };

  # Enable the GNOME Desktop Environment.
  services.displayManager.gdm.enable = true;
  services.desktopManager.gnome.enable = true;

  # Configure keymap in X11
  services.xserver.xkb = {
    layout = "br";
    variant = "";
  };

  # Configure console keymap
  console.keyMap = "br-abnt2";

  # Enable CUPS to print documents.
  services.printing.enable = true;

  # Enable sound with pipewire.
  services.pulseaudio.enable = false;
  security.rtkit.enable = true;
  services.pipewire = {
    enable = true;
    alsa.enable = true;
    alsa.support32Bit = true;
    pulse.enable = true;
    # If you want to use JACK applications, uncomment this
    #jack.enable = true;

    # Use the WirePlumber session manager
    #wireplumber.enable = true;
  };

  # Enable touchpad support (enabled default in most desktopManager).
  # services.libinput.enable = true;

  # Define a user account. Don't forget to set a password with 'passwd'.
  users.users."cadu" = {
    isNormalUser = true;
    description = "Carlos Edurado";
    extraGroups = [ "networkmanager" "wheel" ];
    shell = pkgs.fish;
    packages = with pkgs; [
    #  thunderbird
    ];
  };
  programs.fish.enable = true;


  # Install firefox.
  programs.firefox.enable = true;

  # Allow unfree packages
  nixpkgs.config.allowUnfree = true;

  #fontes bonitinhas
  fonts.packages = with pkgs; [
    nerd-fonts.jetbrains-mono
  ];

  # List packages installed in system profile. !!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
  # You can use https://search.nixos.org/ to find more packages (and options).
  environment.systemPackages = with pkgs; [
    vim # Do not forget to add an editor to edit configuration.nix! The Nano editor is also installed by default.
    wget
    pkgs.brave
    pkgs.vscode
    pkgs.obsidian
    pkgs.git
    pkgs.nodejs_22
    pkgs.corepack
    pkgs.typescript
    pkgs.typescript-language-server
    pkgs.fastfetch
    pkgs.kitty
    pkgs.flutter
    pkgs.android-tools
    pkgs.pulseaudio
    pkgs.pavucontrol
    pkgs.jetbrains.webstorm
    pkgs.legcord
    pkgs.vicinae
    pkgs.go
    pkgs.sqlite
    

    #///tudo aq pro neovim
    pkgs.neovim        # editor base
    pkgs.ripgrep        # busca usada pelo Telescope/LazyVim
    pkgs.fd             # busca de arquivos
    pkgs.gcc            #compilador C e ajuda neovim
    pkgs.unzip         
    pkgs.lazygit   
    pkgs.tree-sitter
    #/// aq termina pro neovim
       
       
    #/// para o gnome
    pkgs.gnomeExtensions.blur-my-shell
    pkgs.gnome-extension-manager
    pkgs.gnome-tweaks 
    pkgs.gnomeExtensions.top-bar-organizer
    pkgs.gnomeExtensions.quick-settings-tweaker
    pkgs.gnomeExtensions.desktop-cube
  ];
  
    # Vicinae: sobe o daemon junto com a sessão gráfica
    #faz o vicinae iniciar junto do sistema
  systemd.user.services.vicinae = {
    description = "Vicinae launcher server";
    wantedBy = [ "graphical-session.target" ];
    partOf = [ "graphical-session.target" ];
    after = [ "graphical-session.target" ];
    path = [ "/run/current-system/sw" "/etc/profiles/per-user/cadu" ];
    serviceConfig = {
      ExecStart = "${pkgs.vicinae}/bin/vicinae server";
      Restart = "on-failure";
      RestartSec = 2;
    };
  };

  # Some programs need SUID wrappers, can be configured further or are
  # started in user sessions.
  # programs.mtr.enable = true;
  # programs.gnupg.agent = {
  #   enable = true;
  #   enableSSHSupport = true;
  # };

  # List services that you want to enable:

  # Enable the OpenSSH daemon.
  # services.openssh.enable = true;

  # Open ports in the firewall.
  # networking.firewall.allowedTCPPorts = [ ... ];
  # networking.firewall.allowedUDPPorts = [ ... ];
  # Or disable the firewall altogether.
  # networking.firewall.enable = false;

  # Copy the NixOS configuration file and link it from the resulting system
  # (/run/current-system/configuration.nix). This is useful in case you
  # accidentally delete configuration.nix.
  # system.copySystemConfiguration = true;

  # This option defines the first version of NixOS you have installed on this particular machine,
  # and is used to maintain compatibility with application data (e.g. databases) created on older NixOS versions.
  #
  # Most users should NEVER change this value after the initial install, for any reason,
  # even if you've upgraded your system to a new NixOS release.
  #
  # This value does NOT affect the Nixpkgs version your packages and OS are pulled from,
  # so changing it will NOT upgrade your system - see https://nixos.org/manual/nixos/stable/#sec-upgrading for how
  # to actually do that.
  #
  # This value being lower than the current NixOS release does NOT mean your system is
  # out of date, out of support, or vulnerable.
  #
  # Do NOT change this value unless you have manually inspected all the changes it would make to your configuration,
  # and migrated your data accordingly.
  #
  # For more information, see `man configuration.nix` or https://nixos.org/manual/nixos/stable/options#opt-system.stateVersion .
  system.stateVersion = "26.05"; # Did you read the comment?

}
```