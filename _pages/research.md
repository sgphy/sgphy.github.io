---
layout: single
title: "Research"
permalink: /research/
author_profile: true
mathjax: true
---
{% include base_path %}
{% for post in site.research reversed %}
  {% include archive-single.html %}
{% endfor %}

---
layout: archive
title: "Research"
permalink: /research/
author_profile: true
---

## Complex oxides: one structure, many physics

Take a transition-metal ion $$B$$, put it at the centre of an oxygen octahedron, and let a larger cation $$A$$ fill the gaps between octahedra. This is the perovskite $$ABO_3$$. How well the ions fit together is set by the Goldschmidt tolerance factor $$t=\frac{r_A+r_O}{\sqrt{2}\,(r_B+r_O)}$$. When $$t<1$$ the octahedra tilt, which narrows the electronic bands, and when $$B$$ is a small ion the crystal can gain energy by moving it off-centre.

The transition-metal $$d$$ electrons are what make these materials unusual. They sit in narrow bands where the Coulomb repulsion $$U$$ between two electrons on the same site is comparable to the bandwidth $$W$$, so the independent-electron picture fails. Charge, spin, orbital and lattice degrees of freedom end up with similar energy scales, and a small push on one moves the others. This is why one structure hosts high-temperature superconductivity,[^bm] colossal magnetoresistance,[^cmr] ferroelectricity, magnetism, and a conducting electron gas between two insulators.[^lao]

Ferroelectricity and magnetism are a good example of the tension. Ferroelectricity in $$\text{BaTiO}_3$$ comes from hybridisation between empty Ti $$3d$$ and filled O $$2p$$ states, which wants the $$d$$ shell empty.[^cohen] Magnetism needs a partly filled $$d$$ shell. The two requirements exclude each other, which is why magnetic ferroelectrics are rare[^hill] and why $$\text{BiFeO}_3$$, which has both orders at room temperature, is such a prized exception.[^bfo]

## Oxide thin films, strain and membranes

In an oxide the lattice is not a passive background: polarization, magnetic exchange and orbital occupation all depend on bond lengths and angles. A film grown epitaxially on a substrate has its in-plane lattice parameter pinned to the substrate's, so a mismatch $$\epsilon_{xx}$$ is imposed on it directly. For an isotropic film the out-of-plane response follows from the Poisson ratio $$\nu$$, $$\epsilon_{zz}=-\tfrac{2\nu}{1-\nu}\,\epsilon_{xx}$$, so the unit cell is distorted in a controlled way. A strain of 1% is small by engineering standards, but it can shift a ferroelectric transition by hundreds of kelvin, as Landau-Ginzburg-Devonshire theory predicted[^pertsev] and experiments on $$\text{BaTiO}_3$$ confirmed.[^choi] Strain can therefore be used to design phases that do not exist in the bulk,[^schlom] and to shift the transition temperature of a correlated oxide such as $$\text{VO}_2$$.[^muraoka]

The substrate is also a constraint. It clamps the film, so the film cannot change its in-plane size however strongly the physics asks for it. Releasing a film by etching a water-soluble sacrificial layer removes this constraint.[^mem] Freestanding oxide membranes can be bent and stretched much further than clamped films, with ferroelectric ones showing continuous rotation of the dipoles under large strain gradients.[^dong] A membrane suspended over a hole is also a mechanical resonator: any strain generated in it by light, field or temperature appears as motion that can be measured, which makes the sample and the sensor the same object.

## Ferroelectrics for devices: hafnia and antiferroelectrics

Perovskite ferroelectrics are hard to scale down and to integrate with silicon, which held back ferroelectric memories. The discovery of ferroelectricity in doped hafnium oxide thin films changed that, since $$\text{HfO}_2$$ is already a standard material in transistors.[^boscke] In $$\text{Hf}_x\text{Zr}_{1-x}\text{O}_2$$ the polar phase is a metastable orthorhombic one, and which phase forms depends on thickness, strain, dopants and oxygen vacancies, so understanding the film means understanding its chemistry and defects as well as its structure. Antiferroelectrics such as $$\text{PbZrO}_3$$ are the other half of the story: neighbouring dipoles cancel in zero field, and a large field switches them into a polar state, which gives a double hysteresis loop that can store and release charge efficiently. Both classes are used in capacitors, and both have a strong coupling between electric field and strain.

## X-ray scattering and spectroscopy

"X-ray scattering" covers several different questions, depending on what is measured.

**Where are the atoms (diffraction).** Bragg's law $$2d\sin\theta=\lambda$$ ties the angle of a diffraction peak to the spacing between atomic planes. A shift of the peak, $$\Delta\theta=-(\Delta d/d)\tan\theta$$, is a direct reading of strain, the peak width gives coherence length and disorder, and the oscillations around a film peak (Laue fringes) give its thickness to within one unit cell. Mapping the intensity around a peak in two dimensions (reciprocal-space mapping) separates strain from tilt.

**What are the electrons doing (absorption spectroscopy).** In X-ray absorption spectroscopy (XAS) a core electron is excited into empty states, so the spectrum is specific to the chemical element and its valence, bonding and local symmetry. With circularly polarised light, the difference between spectra for opposite helicity in a magnetic field gives X-ray magnetic circular dichroism (XMCD), which is element-specific and, through sum rules, separates orbital from spin magnetic moments.[^sumrules] This matters in oxides because the magnetism is carried by a few specific ions.

**Where exactly in the structure (standing waves).** When an incident beam and its Bragg reflection overlap, they interfere to form an X-ray standing wave whose period equals the lattice-plane spacing, or the bilayer period in a superlattice.[^bc] Rocking the sample through the Bragg condition moves the nodes by half a period, so the signal from an absorbing atom changes depending on where it sits. Combined with XAS, this gives site- and depth-resolved information from inside a stack.[^zeg]

**What is a single nanocrystal doing (coherent imaging).** With a coherent beam, the intensity around a Bragg peak from one nanocrystal can be inverted to a three-dimensional image. The phase of the reconstruction is $$\phi=\mathbf{Q}\cdot\mathbf{u}$$, the projection of the atomic displacement $$\mathbf{u}$$ along the scattering vector, so Bragg coherent diffraction imaging (BCDI) maps strain inside a single particle.[^bcdi]

**Neutrons.** Neutrons scatter from nuclei and carry a spin, so neutron diffraction sees magnetic order and light elements such as oxygen and hydrogen that X-rays see poorly.

**Adding time.** In a pump-probe experiment, a femtosecond laser pulse excites the sample and a delayed X-ray pulse measures the structure. Stepping the delay builds a movie. The time resolution decides which physics is accessible: X-ray free-electron lasers reach tens of femtoseconds, fast enough to see the lattice respond within one vibrational period,[^xfel] while storage-ring sources reach tens of picoseconds, which is long enough to follow strain waves that cross a film at the speed of sound (a few km/s, so a few hundred nanometres per 100 ps). The same measurement can be done with XAS in place of diffraction, so the change in electronic structure can be tracked as well as the lattice.

## Optoelectronics

When a photon is absorbed, an electron goes to a higher state and leaves a hole behind. What happens next depends on the material, and it is the reason there are so many kinds of solar cell. For any single-junction cell, detailed balance gives the Shockley-Queisser limit of about 33%:[^sq] photons below the gap are lost, and photons above it lose the excess energy as heat within picoseconds. The rest of the field is about the different ways of dealing with this and with the losses to defects.

**Organic solar cells.** In an organic semiconductor the electron and hole stay bound as an exciton with a binding energy of a few hundred meV, much larger than the thermal energy of 25 meV. They are split only at an interface between a donor and an acceptor, which has to be reached before the exciton decays. Exciton diffusion lengths are of order 10 nm, so a flat bilayer wastes most of the light, and the solution was to blend the two materials into an interpenetrating network, the bulk heterojunction.[^bhj] The classic example is the polymer P3HT blended with the fullerene PCBM, on a PEDOT:PSS hole-collecting layer. Its efficiency depends on the nanoscale morphology the blend adopts as it dries.

**Quantum-dot solar cells.** A semiconductor nanocrystal smaller than its exciton Bohr radius confines the carriers, and the band gap increases as the size decreases.[^brus] In PbS, with a bulk gap of 0.41 eV and a Bohr radius near 18 nm, this lets the gap be tuned across the solar spectrum by size alone. A dot is mostly surface, though, and unsatisfied bonds at the surface create states in the gap that trap carriers. Surface passivation, by ligands and halides, is therefore the central problem of the field.[^tang] There is also a more speculative attraction: a high-energy carrier in a dot can sometimes make a second exciton before it loses its energy as heat, which is one route past the Shockley-Queisser limit.[^meg]

**Halide perovskites.** Lead halide perovskites were first used as sensitisers in solar cells in 2009[^kojima] and have since reached efficiencies comparable to silicon. They combine strong absorption with long carrier lifetimes, even though they are made from solution and have many defects. Their stability remains the main obstacle.

**Ferroelectric photovoltaics.** In a polar crystal, a junction is unnecessary. The lack of inversion symmetry gives photoexcited carriers a preferred direction, so a current flows in the bulk under uniform illumination. In the shift-current mechanism the electron is excited to a state whose centre of charge is displaced in space, and the current follows from this displacement, called the shift vector.[^vbk][^sipe] The current reverses with the polarization, and it can in principle be calculated from the band structure.[^young] It has been predicted to beat the Shockley-Queisser limit in some ferroelectrics,[^spanier] and photovoltages larger than the band gap have been reported in $$\text{BiFeO}_3$$, although these were attributed to domain walls.[^yang] The open question I worked on is what carriers actually do in space and time after excitation.

**Photostriction.** The carriers that give the current also screen the polarization, and since polarization and strain are coupled in a ferroelectric, the crystal changes shape under light.[^ps] Two mechanisms compete: the inverse piezoelectric response to the photovoltaic field, and the change in lattice from excited carriers themselves. Light then acts as a remote, wireless actuator, and it has been seen in $$\text{BiFeO}_3$$ crystals.[^kundys]

## Light-driven phase transitions

$$\text{VO}_2$$ is metallic and has the rutile structure above about 340 K. Below this temperature it becomes an insulator with paired vanadium atoms (monoclinic $$M_1$$) and a gap of about 0.6 eV.[^morin] Whether the gap comes from the lattice dimerisation (a Peierls mechanism) or from electron-electron repulsion (a Mott mechanism) has been argued about since the 1970s,[^good] since both change at the same time and in the same direction.

Time-resolved experiments are a way to separate them, because they can look at which one moves first. Femtosecond measurements find that the structure takes tens of femtoseconds to respond, which is a vibrational time scale.[^cav] Light is also a different kind of control from temperature. Heating moves the system along the equilibrium phase diagram, while a pulse excites electrons first and the lattice follows later, which can lead to pathways and metastable states that are not reached on heating.[^hidden] The problem is made harder by the fact that strain stabilises other phases in the same film, so several structures can coexist in a few tens of nanometres. This is the reason to look at single nanocrystals, with the coherent imaging described above, to separate the physics of a single domain from the physics of their interactions.

## Notes and references

[^bm]: Bednorz, J. G. & Müller, K. A. Possible high-$$T_c$$ superconductivity in the Ba-La-Cu-O system. *Z. Phys. B* **64**, 189 (1986). The Nobel Prize followed in 1987, one of the quickest on record.

[^cmr]: Jin, S. *et al.* Thousandfold change in resistivity in magnetoresistive La-Ca-Mn-O films. *Science* **264**, 413 (1994).

[^lao]: Ohtomo, A. & Hwang, H. Y. A high-mobility electron gas at the LaAlO3/SrTiO3 heterointerface. *Nature* **427**, 423 (2004). Both materials are insulators; the conductivity exists only at the boundary.

[^cohen]: Cohen, R. E. Origin of ferroelectricity in perovskite oxides. *Nature* **358**, 136 (1992).

[^hill]: Hill, N. A. Why are there so few magnetic ferroelectrics? *J. Phys. Chem. B* **104**, 6694 (2000).

[^bfo]: Wang, J. *et al.* Epitaxial BiFeO3 multiferroic thin film heterostructures. *Science* **299**, 1719 (2003). In $$\text{BiFeO}_3$$ the polarization comes from the $$A$$-site Bi lone pair, and the magnetism from the Fe on the $$B$$ site, so the two orders use different ions.

[^pertsev]: Pertsev, N. A., Zembilgotov, A. G. & Tagantsev, A. K. Effect of mechanical boundary conditions on phase diagrams of epitaxial ferroelectric thin films. *Phys. Rev. Lett.* **80**, 1988 (1998).

[^choi]: Choi, K. J. *et al.* Enhancement of ferroelectricity in strained BaTiO3 thin films. *Science* **306**, 1005 (2004).

[^schlom]: Schlom, D. G. *et al.* Strain tuning of ferroelectric thin films. *Annu. Rev. Mater. Res.* **37**, 589 (2007).

[^muraoka]: Muraoka, Y. & Hiroi, Z. Metal-insulator transition of VO2 thin films grown on TiO2 (001) and (110) substrates. *Appl. Phys. Lett.* **80**, 583 (2002).

[^mem]: Lu, D. *et al.* Synthesis of freestanding single-crystal perovskite films and heterostructures by etching of sacrificial water-soluble layers. *Nat. Mater.* **15**, 1255 (2016).

[^dong]: Dong, G. *et al.* Super-elastic ferroelectric single-crystal membrane with continuous electric dipole rotation. *Science* **366**, 475 (2019).

[^boscke]: Böscke, T. S. *et al.* Ferroelectricity in hafnium oxide thin films. *Appl. Phys. Lett.* **99**, 102903 (2011).

[^sumrules]: Thole, B. T. *et al.* X-ray circular dichroism as a probe of orbital magnetization. *Phys. Rev. Lett.* **68**, 1943 (1992); Carra, P. *et al.* X-ray circular dichroism and local magnetic fields. *Phys. Rev. Lett.* **70**, 694 (1993).

[^bc]: Batterman, B. W. & Cole, H. Dynamical diffraction of X rays by perfect crystals. *Rev. Mod. Phys.* **36**, 681 (1964).

[^zeg]: Zegenhagen, J. Surface structure determination with X-ray standing waves. *Surf. Sci. Rep.* **18**, 199 (1993).

[^bcdi]: Robinson, I. & Harder, R. Coherent X-ray diffraction imaging of strain at the nanoscale. *Nat. Mater.* **8**, 291 (2009).

[^xfel]: An X-ray free-electron laser delivers about $$10^{12}$$ photons in a pulse a few tens of femtoseconds long, so a single pulse can give a usable diffraction pattern before the sample has time to move.

[^sq]: Shockley, W. & Queisser, H. J. Detailed balance limit of efficiency of p-n junction solar cells. *J. Appl. Phys.* **32**, 510 (1961). The maximum is at a gap near 1.3 eV.

[^bhj]: Yu, G., Gao, J., Hummelen, J. C., Wudl, F. & Heeger, A. J. Polymer photovoltaic cells: enhanced efficiencies via a network of internal donor-acceptor heterojunctions. *Science* **270**, 1789 (1995).

[^brus]: Brus, L. E. Electron-electron and electron-hole interactions in small semiconductor crystallites: the size dependence of the lowest excited electronic state. *J. Chem. Phys.* **80**, 4403 (1984). To lowest order the gap increases as $$\hbar^2\pi^2/2\mu R^2$$, where $$\mu$$ is the reduced mass of the electron-hole pair and $$R$$ the dot radius, minus a Coulomb term.

[^tang]: Tang, J. *et al.* Colloidal-quantum-dot photovoltaics using atomic-ligand passivation. *Nat. Mater.* **10**, 765 (2011).

[^meg]: Schaller, R. D. & Klimov, V. I. High efficiency carrier multiplication in PbSe nanocrystals: implications for solar energy conversion. *Phys. Rev. Lett.* **92**, 186601 (2004).

[^kojima]: Kojima, A., Teshima, K., Shirai, Y. & Miyasaka, T. Organometal halide perovskites as visible-light sensitizers for photovoltaic cells. *J. Am. Chem. Soc.* **131**, 6050 (2009). The first cells were a few percent efficient and dissolved in the electrolyte within minutes.

[^vbk]: von Baltz, R. & Kraut, W. Theory of the bulk photovoltaic effect in pure crystals. *Phys. Rev. B* **23**, 5590 (1981).

[^sipe]: Sipe, J. E. & Shkrebtii, A. I. Second-order optical response in semiconductors. *Phys. Rev. B* **61**, 5337 (2000).

[^young]: Young, S. M. & Rappe, A. M. First principles calculation of the shift current photovoltaic effect in ferroelectrics. *Phys. Rev. Lett.* **109**, 116601 (2012).

[^spanier]: Spanier, J. E. *et al.* Power conversion efficiency exceeding the Shockley-Queisser limit in a ferroelectric insulator. *Nat. Photon.* **10**, 611 (2016).

[^yang]: Yang, S. Y. *et al.* Above-bandgap voltages from ferroelectric photovoltaic devices. *Nat. Nanotechnol.* **5**, 143 (2010).

[^ps]: Kundys, B. Photostrictive materials. *Appl. Phys. Rev.* **2**, 011301 (2015).

[^kundys]: Kundys, B., Viret, M., Colson, D. & Kundys, D. O. Light-induced size changes in BiFeO3 crystals. *Nat. Mater.* **9**, 803 (2010).

[^morin]: Morin, F. J. Oxides which show a metal-to-insulator transition at the Neel temperature. *Phys. Rev. Lett.* **3**, 34 (1959). The transition is at about 67 °C, so it can be driven with a hot plate.

[^good]: Goodenough, J. B. The two components of the crystallographic transition in VO2. *J. Solid State Chem.* **3**, 490 (1971).

[^cav]: Cavalleri, A. *et al.* Femtosecond structural dynamics in VO2 during an ultrafast solid-solid phase transition. *Phys. Rev. Lett.* **87**, 237401 (2001).

[^hidden]: A well-known case of light reaching a state that heating does not is the "hidden" metallic state in 1T-TaS2: Stojchevska, L. *et al.* Ultrafast switching to a stable hidden quantum state in an electronic crystal. *Science* **344**, 177 (2014).

***
**Footnotes**

The footnotes in the page will be returned following this line, return to the section on <a href="#footnotes">Markdown Footnotes</a>.

