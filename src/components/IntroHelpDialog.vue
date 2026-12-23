<template>
    <v-dialog v-model="dialog" persistent max-width="600">
        <template v-slot:activator="{ on, attrs }">
            <v-btn v-bind="attrs" class="white pink--text text--darken-1 mb-2 feature-button button-row tutorial-font" v-on="on"> Tutorial </v-btn>
        </template>
        <v-card class="tutorial-font">
            <v-card-title class="headline dialog-title">{{ pageTitle }}</v-card-title>
            <v-card-text>
                <div class="section-title">Developer</div>
                <p class="body-text">{{ selectedVersion.developers }}</p>

                <div v-if="selectedVersion.publicationTitle">
                    <div class="subsection-title">Academic Publications:</div>
                    <p class="body-text">{{ selectedVersion.publicationTitle }}</p>
                    <a class="body-text" :href="selectedVersion.publicationUrl" target="_blank" rel="noopener noreferrer">{{ selectedVersion.publicationUrl }}</a>
                </div>

                <div v-if="selectedVersion.readmeUrl">
                    <div class="subsection-title">README:</div>
                    <a class="body-text" :href="selectedVersion.readmeUrl" target="_blank" rel="noopener noreferrer">{{ selectedVersion.readmeUrl }}</a>
                </div>

                <div v-if="selectedVersion.videoNote">
                    <div class="section-title">Videos</div>
                    <p class="body-text">
                        {{ selectedVersion.videoNote }}
                        <a href="#" @click.prevent="page = 1">Go to the V1.0 tutorial videos</a>.
                    </p>
                </div>

                <div v-if="selectedVersion.showVideos">
                    <div class="section-title">Videos</div>

                    <div class="video-block">
                        <div class="video-label">Introduction</div>
                        <iframe
                            width="355"
                            height="200"
                            :src="selectedVersion.introductionVideoUrl"
                            frameborder="0"
                            allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
                            allowfullscreen
                        />
                    </div>

                    <div class="video-block">
                        <div class="video-label">Long Tutorial</div>
                        <iframe
                            width="355"
                            height="200"
                            :src="selectedVersion.longTutorialVideoUrl"
                            frameborder="0"
                            allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
                            allowfullscreen
                        />
                    </div>

                    <br />
                </div>

                <div v-if="selectedVersion.guiDifferences && selectedVersion.guiDifferences.length">
                    <div class="section-title">GUI Differences vs {{ selectedVersion.previousVersion }}</div>
                    <ul>
                        <li v-for="(item, idx) in selectedVersion.guiDifferences" :key="`gui-${selectedVersion.label}-${idx}`">
                            {{ item }}
                        </li>
                    </ul>
                </div>

                <div v-if="selectedVersion.workflowImprovements && selectedVersion.workflowImprovements.length">
                    <div class="section-title">Workflow Improvements</div>
                    <ul>
                        <li v-for="(item, idx) in selectedVersion.workflowImprovements" :key="`workflow-${selectedVersion.label}-${idx}`">
                            {{ item }}
                        </li>
                    </ul>
                </div>

                <div v-if="selectedVersion.showDesignsFromLiterature">
                    <div class="section-title">Designs From Literature</div>
                    <p class="body-text">
                        Check the various designs from microfluidic literature recreated in 3DµF can be found
                        <a href="https://cidarlab.github.io/3DuF-Paper-Designs/" target="_blank" rel="noopener noreferrer">here</a>.
                    </p>
                </div>

                <div v-if="selectedVersion.showUsage">
                    <div class="section-title">Usage</div>
                    <table class="tg">
                        <tr>
                            <td class="tg-yw4l">
                                <pre>del</pre>
                            </td>
                            <td class="tg-yw4l">- Delete Feature</td>
                        </tr>
                        <tr>
                            <td class="tg-yw4l">
                                <pre>F</pre>
                            </td>
                            <td class="tg-yw4l">- Reset Canvas</td>
                        </tr>
                        <tr>
                            <td class="tg-yw4l">
                                <pre>Esc</pre>
                            </td>
                            <td class="tg-yw4l">- Activate Select Tool/ Deselect Selected Components</td>
                        </tr>
                        <tr>
                            <td class="tg-yw4l">
                                <pre>ctrl+C, ctrl+V</pre>
                            </td>
                            <td class="tg-yw4l">- Activate Component Copy Mode</td>
                        </tr>
                        <tr>
                            <td class="tg-yw4l">
                                <pre>ctrl+Z</pre>
                            </td>
                            <td class="tg-yw4l">- Undo Last Edit</td>
                        </tr>
                        <tr>
                            <td class="tg-yw4l">
                                <pre>ctrl+A</pre>
                            </td>
                            <td class="tg-yw4l">- Select All</td>
                        </tr>
                        <tr>
                            <td class="tg-yw4l">
                                <pre>ctrl+S</pre>
                            </td>
                            <td class="tg-yw4l">- Save JSON file</td>
                        </tr>
                        <tr>
                            <td class="tg-yw4l">
                                <pre>left click</pre>
                            </td>
                            <td class="tg-yw4l">- Place Feature</td>
                        </tr>
                        <tr>
                            <td class="tg-yw4l">
                                <pre>right click</pre>
                            </td>
                            <td class="tg-yw4l">- Select Feature</td>
                        </tr>
                        <tr>
                            <td class="tg-yw4l">
                                <pre>mouse scroll</pre>
                            </td>
                            <td class="tg-yw4l">- Zoom</td>
                        </tr>
                        <tr>
                            <td class="tg-yw4l">
                                <pre>arrow keys</pre>
                            </td>
                            <td class="tg-yw4l">- Pan</td>
                        </tr>
                    </table>
                </div>

                <p class="body-text contact-line">
                    <b>Send in comments, suggestions and issues to </b>
                    <a href="mailto: 3dufhelp@gmail.com">3dufhelp@gmail.com</a>.
                </p>
            </v-card-text>
            <v-card-actions>
                <v-spacer />
                <div>
                    <v-btn v-for="(version, index) in versions" :key="version.label" text :color="page === index + 1 ? 'pink darken-1' : ''" @click="page = index + 1">
                        {{ version.label }}
                    </v-btn>
                </div>
                <v-spacer />
                <v-btn color="green darken-1" text @click="dialog = false"> Close </v-btn>
            </v-card-actions>
        </v-card>
    </v-dialog>
</template>

<script>
export default {
    data() {
        return {
            dialog: false,
            page: 1,
            versions: [
                {
                    label: "V1.0",
                    readmeUrl: "https://github.com/CIDARLAB/3DuF/blob/Neptune_Render/doc/versions/README_v1.0.md",
                    previousVersion: null,
                    developers: "Aaron Heuckroth, Joshua Lippai and Radhakrishna Sanka",
                    publicationTitle:
                        "Sanka, Radhakrishna, Joshua Lippai, Dinithi Samarasekera, Sarah Nemsick, and Douglas Densmore. “3DμF - Interactive Design Environment for Continuous Flow Microfluidic Devices.” Scientific Reports 9, no. 1 (December 2019).",
                    publicationUrl: "https://doi.org/10.1038/s41598-019-45623-z",
                    showVideos: true,
                    showUsage: true,
                    showDesignsFromLiterature: false,
                    introductionVideoUrl: "https://www.youtube.com/embed/05nU8eQ73U8",
                    longTutorialVideoUrl: "https://www.youtube.com/embed/YOrnnZjma28"
                },
                {
                    label: "V1.1",
                    readmeUrl: "https://github.com/CIDARLAB/3DuF/blob/Neptune_Render/doc/versions/README_v1.1.md",
                    previousVersion: "V1.0",
                    developers: "Yangruirui Zhou, Eric Xie and Radhakrishna Sanka",
                    showVideos: false,
                    showUsage: false,
                    showDesignsFromLiterature: false,
                    guiDifferences: [
                        "Added blackbox rendering for unsupported/unknown components so incomplete imports stay visible on canvas; blackbox was cleaned out of the normal Features sidebar.",
                        "Added the terrace primitive alongside existing library components.",
                        "Extended feature settings with mirrorByX / mirrorByY reflection controls, including rotation and mirroring about geoCenter.",
                        "Improved renderer behavior so mirrored/transformed features and ports load more consistently from JSON in 2D views."
                    ],
                    workflowImprovements: [
                        "Unknown components remain editable as placeholders instead of silently disappearing from visual output.",
                        "Reflection and geoCenter transforms reduce manual redraw work when creating symmetric layouts.",
                        "Primitive-server device rendering corrections make final layout checks and export preparation more reliable.",
                        "Neptune can open a design in 3DuF with one click via the JSON postMessage bridge.",
                        "A local-development CLI helps verify the 3DuF frontend when running on localhost."
                    ],
                    introductionVideoUrl: "https://www.youtube.com/embed/05nU8eQ73U8",
                    longTutorialVideoUrl: "https://www.youtube.com/embed/YOrnnZjma28"
                },
                {
                    label: "V1.2",
                    readmeUrl: "https://github.com/CIDARLAB/3DuF/blob/Neptune_Render/README.md",
                    previousVersion: "V1.1",
                    developers: "Yangruirui Zhou",
                    showVideos: false,
                    videoNote: "Tutorial videos for V1.2 have not been recorded yet. The V1.0 videos still cover the basic workflow.",
                    showUsage: true,
                    showDesignsFromLiterature: true,
                    guiDifferences: [
                        "Added an All/Ports toggle above Export (same interaction pattern as FLOW/CTRL). Ports shows only flow (blue) and control (red) port circles; All restores the full layout.",
                        "Neptune LFR DIYCOMPONENT parts now render as built-in black-box placeholders instead of disappearing when the custom library entry is missing.",
                        "Square-profile channels fill the outer corner at 90° turns, so compiled CHANNEL JSON no longer shows a gap at the joint.",
                        "Square channels now use one constant-width outline per run: right angles stay sharp, other bends are rounded at half the channel width, and DXF export writes the same walls as the canvas.",
                        "Component and connection settings show the netlist ID from the imported JSON for cross-checking with Parchmint / Neptune.",
                        "Mixer settings include edgeBend1 / edgeBend2; ports sit at the tip-square center. Connecting channels (rounded or square, any width) terminate on that same center. Default bendSpacing is 1400 µm and bendLength is 2000 µm.",
                        "MUX / TREE / YTREE settings use leafSpace and stageSpace; MUX valve pads use valveWidthX / valveWidthY. YTREE ports sit at RoundedChannel stadium-cap centers.",
                        "MUX3D settings use leafSpace and outletLength (straight outlet-channel length). Changing out rebuilds side CONTROL ports so leftover dots from a larger mux disappear.",
                        "Parameter tables sort related keys together, and componentSpacing keepout is visible with a 2000 µm default.",
                        "Connection sidebar labels Channel type (square vs rounded); Edit Device refreshes spans when opened after a load; Move / Specify Position uses µm.",
                        "Parchmint FLOW and CONTROL layers open on the same physical level in the layer toolbar instead of as separate levels.",
                        "Each component uses a single depth (etch/extrusion z) on its layer. For region-specific depths, export DXF and edit in Fusion 360.",
                        "TREE / YTREE / MUX / MUX3D out must be an integer ≥ 2. Non-powers of 2 round up to the next 2ⁿ, and a yellow banner at the top of the canvas explains the change.",
                        "In component settings, Enter applies pending changes and Shift+Enter runs Reset. Number fields stay inside min/max, and Delete types in the field instead of removing canvas objects.",
                        "MUX, MUX3D, and YTREE facing follows the rotation setting. in ≥ out no longer turns the device an extra 180°.",
                        "In the Import dialog, Enter / NumpadEnter confirms the selected file and Escape closes the dialog. Enter with no file chosen does nothing."
                    ],
                    workflowImprovements: [
                        "Use Ports view when preparing a cover layer: even droplet devices need a closed second layer so fluid can flow inside channels instead of open grooves.",
                        "For cover-layer fabrication, JSON, DXF, SVG, and GCode downloads include a ports-only file in the same format as the full design.",
                        "Newly placed ports default to a 1 mm radius; channels and valve gaps default to 600 µm so FLOW pipes and VALVE3D slots match.",
                        "A channel terminates on the mixer tip-square center (and on its own tip-circle / tip-square center) regardless of which side is wider.",
                        "VALVE3D flow gaps are clipped geometrically on import so the host channel stays interrupted at the valve slit.",
                        "Reset on an imported object restores its uploaded JSON parameters; hand-placed objects still reset to library defaults.",
                        "Import / Escape clears placement ghosts so zoom cannot resurrect a stale component. Older JSON is filled with missing library defaults so new parameters still appear after you reopen a design.",
                        "3DuF models one depth per feature/layer. After DXF export you can refine local depths in Fusion 360 if needed.",
                        "If a TREE / YTREE / MUX / MUX3D outlet count is not a power of 2, the device is drawn as the next 2ⁿ tree so the footprint stays consistent.",
                        "Deleting a component also removes connections that pointed at it, so the saved design still opens. Bend handles and zero-length route pieces no longer leave gray dots.",
                        "Set MUX, MUX3D, and YTREE facing with rotation. A larger in than out does not flip the drawing on its own.",
                        "When a design loads, channel tips that stopped on a YTREE AABB rim are moved onto the stadium-cap centers so rounded connections fully cover the openings.",
                        "When drawing a channel, click the port you want: the closest port wins when it is clearly nearer than its neighbour, so tightly spaced YTREE leaves are easy to pick."
                    ],
                }
            ]
        };
    },
    created() {
        this.page = this.versions.length;
    },
    computed: {
        selectedVersion() {
            return this.versions[this.page - 1] || this.versions[0];
        },
        currentVersionLabel() {
            const currentVersion = this.versions[this.versions.length - 1];
            return currentVersion ? currentVersion.label : "";
        },
        pageTitle() {
            const suffix = this.selectedVersion.label === this.currentVersionLabel ? " (Current Version)" : "";
            return `Tutorial ${this.selectedVersion.label}${suffix}`;
        }
    }
};
</script>

<style lang="scss" scoped>
.tutorial-font {
    font-family: "Roboto", sans-serif !important;
}

.dialog-title {
    font-size: 28px !important;
    font-weight: 700;
}

.section-title {
    font-size: 20px;
    font-weight: 600;
    margin: 12px 0 6px;
}

.subsection-title {
    font-size: 18px;
    font-weight: 600;
    margin: 10px 0 6px;
}

.body-text,
ul li,
.tg td {
    font-size: 16px;
    line-height: 1.6;
}

.video-label {
    font-size: 18px;
    font-weight: 500;
    margin-bottom: 6px;
}

.video-block {
    margin-bottom: 14px;
}

.contact-line {
    margin-top: 20px;
}
</style>
