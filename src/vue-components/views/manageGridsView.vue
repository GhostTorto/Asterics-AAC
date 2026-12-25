<template>
    <div class="all-grids-view overflow-content box">
        <div style="display: none">
            <input type="file" id="inputFileBackup" @change="importBackupFromFile" accept=".grd, .obf, .obz, .txt, .json, .zip, application/json, application/zip, application/octet-stream, application/x-zip-compressed, multipart/x-zip"/>
        </div>
        <header-icon full-header="true"></header-icon>
        <div class="srow content text-content" v-if="showLoading || grids === null">
            <div class="grid-container grid-mask">
                <i class="fas fa-4x fa-spinner fa-spin" style="position: relative;"/>
            </div>
        </div>
        <nav-tabs v-if="graphList && graphList.length > 0 && !showLoading" v-model="currentTab" :tab-labels="Object.values(TABS)"/>
        <div class="srow content text-content" v-if="graphList && graphList.length > 0  && !showLoading">
            <div v-if="currentTab === TABS.TAB_ALL_GRIDS && selectedGraphElement" class="details-panel">
                <h1>{{headerDetails}}</h1>
                <div class="details-top">
                    <img class="details-thumbnail" :src="selectedGraphElement.grid.thumbnail ? selectedGraphElement.grid.thumbnail.data : imageUtil.getEmptyImage()" alt=""/>
                    <div class="details-info">
                        <p class="details-hint">{{ $t('clickGridCardToSelectGrid') }}</p>
                        <label for="gridName">{{ $t('nameOfGrid') }}</label>
                        <div class="details-name-row">
                            <ui-input id="gridName" type="text" v-model="newLabel[currentLanguage]" maxlength="25" :class="{invalid: !!gridNameError}" :aria-invalid="gridNameError ? 'true' : 'false'" :aria-describedby="gridNameError ? 'gridNameError' : null"/>
                            <ui-button variant="secondary" @click="saveGridLabel" :disabled="isLabelDuplicate(newLabel[currentLanguage])"><i class="fas fa-check" aria-hidden="true"></i> <span>{{ $t('saveName') }}</span></ui-button>
                        </div>
                        <p v-if="gridNameError" id="gridNameError" class="ui-error details-name-error" role="alert">{{ gridNameError }}</p>
                    </div>
                </div>
                <div id="actionGroup" class="details-actions" role="group" :aria-label="$t('actions')">
                    <ui-button variant="secondary" @click="show(selectedGraphElement.grid.id)" :aria-label="$t('open')"><i class="far fa-eye" aria-hidden="true"></i> <span class="hide-mobile">{{ $t('open') }}</span></ui-button>
                    <ui-button variant="secondary" @click="edit(selectedGraphElement.grid.id)" :aria-label="$t('edit')"><i class="far fa-edit" aria-hidden="true"></i> <span class="hide-mobile">{{ $t('edit') }}</span></ui-button>
                    <ui-button variant="secondary" @click="clone(selectedGraphElement.grid.id)" :aria-label="$t('clone')"><i class="far fa-clone" aria-hidden="true"></i> <span class="hide-mobile">{{ $t('clone') }}</span></ui-button>
                    <ui-button variant="secondary" @click="exportCustom(selectedGraphElement.grid.id)" :aria-label="$t('export')"><i class="fas fa-file-export" aria-hidden="true"></i> <span class="hide-mobile">{{ $t('export') }}</span></ui-button>
                    <ui-button variant="secondary" @click="exportToPdf(selectedGraphElement.grid.id)" :aria-label="$t('saveAsPdf')"><i class="far fa-file-pdf" aria-hidden="true"></i> <span class="hide-mobile">{{ $t('saveAsPdf') }}</span></ui-button>
                    <ui-button variant="secondary" @click="deleteGrid(selectedGraphElement.grid.id)" :aria-label="$t('delete')"><i class="far fa-trash-alt" aria-hidden="true"></i> <span class="hide-mobile">{{ $t('delete') }}</span></ui-button>
                </div>
            </div>

            <div v-if="currentTab === TABS.TAB_ALL_GRIDS" class="grid-list-panel">
                <div class="grid-list-header">
                    <div class="grid-list-title">
                        <h1>{{ $t('gridList') }}</h1>
                        <span>{{graphElemsToShow.length}} {{ $t('elements') }}</span>
                    </div>
                    <ui-button variant="secondary" @click="updateAllThumbnails"><i class="fas fa-images" aria-hidden="true"></i> <span>{{ $t('updateAllGridThumbnails') }}</span></ui-button>
                    <ui-button variant="primary" @click="addGrid()"><i class="fas fa-plus" aria-hidden="true"></i> <span>{{ $t('newGrid') }}</span></ui-button>
                </div>
                <div class="grid-list-filter">
                    <div>
                        <label for="searchGrid" class="ui-label">{{ $t('search') }}</label>
                        <ui-input id="searchGrid" type="search" v-model="searchText" :placeholder="$t('PLACEHOLDER_SEARCH_GRID')"/>
                    </div>
                    <div>
                        <label for="selectMode" class="ui-label">{{ $t('gridsToShow') }}</label>
                        <select id="selectMode" v-model="selectValue" @change="reinitContextMenu">
                            <option :value="SELECT_VALUES.ALL_GRIDS">{{ $t('allGrids') }}</option>
                            <option :value="SELECT_VALUES.CONNECTED_GRIDS" v-if="selectedGraphElement">{{connectedGridsOptionLabel}}</option>
                            <option :value="SELECT_VALUES.NOT_REACHABLE_GRIDS" >{{ $t('notReachableGrids') }}</option>
                        </select>
                    </div>
                    <div>
                        <label for="selectOrder" class="ui-label">{{ $t('sortGridsBy') }}</label>
                        <select id="selectOrder" v-model="orderValue" @change="orderChanged">
                            <option :value="ORDER_VALUES.ALPHABET">{{ $t('labelAlphabetically') }}</option>
                            <option :value="ORDER_VALUES.CONNECTION_COUNT" v-if="selectedGraphElement">{{ $t('numberOfConnections') }}</option>
                        </select>
                    </div>
                </div>
                <ul class="grid-cards">
                    <li v-for="elem in graphElemsToShow" :key="elem.grid.id" class="ui-card grid-card" :class="{selected: isSelectedGraphElement(elem)}">
                        <a href="javascript:;" class="grid-card-select" @click="setSelectedGraphElement(elem)" :title="i18nService.getTranslation(elem.grid.label)" :aria-current="isSelectedGraphElement(elem) ? 'true' : null">
                            <span class="grid-card-header">
                                <span class="grid-card-name">{{elem.grid.label | extractTranslation}}</span>
                                <span v-if="isSelectedGraphElement(elem)" class="grid-card-badge"><i class="fas fa-check" aria-hidden="true"></i> {{ $t('selectedGrid') }}</span>
                            </span>
                            <img class="grid-card-thumbnail" :src="elem.grid.thumbnail ? elem.grid.thumbnail.data : imageUtil.getEmptyImage()" alt=""/>
                        </a>
                        <ui-button variant="secondary" class="gridOptions grid-card-actions" :data-grid-id="elem.grid.id" :aria-label="$t('actions') + ': ' + i18nService.getTranslation(elem.grid.label)"><i class="fas fa-ellipsis-v" aria-hidden="true"></i> <span>{{ $t('actions') }}</span> <i class="fas fa-chevron-down" aria-hidden="true"></i></ui-button>
                    </li>
                </ul>
                <p v-show="graphElemsToShow.length === 0">{{ $t('noGrids') }}</p>
            </div>

            <div v-if="currentTab === TABS.TAB_GLOBAL_GRID" class="ui-card tab-panel">
                <h1>{{ $t('globalGrid') }}</h1>
                <p>{{ $t('aGlobalGridIsShownWithinEachOtherGridAndCan') }}</p>
                <div id="globalGridActions" class="tab-action-list" v-if="metadata">
                    <div class="tab-action-row" v-show="!metadata.globalGridActive || !hasGlobalGrid">
                        <ui-button variant="secondary" @click="setGlobalGridActive(true)"><i class="fas fa-globe" aria-hidden="true"></i> <span>{{ $t('activateGlobalGrid') }}</span></ui-button>
                        <span class="tab-action-description">{{ $t('activateGlobalGridDescription') }}</span>
                    </div>
                    <div class="tab-action-row" v-show="metadata.globalGridActive && hasGlobalGrid">
                        <ui-button variant="secondary" @click="setGlobalGridActive(false)"><i class="fas fa-globe" aria-hidden="true"></i> <span>{{ $t('deactivateGlobalGrid') }}</span></ui-button>
                        <span class="tab-action-description">{{ $t('deactivateGlobalGridDescription') }}</span>
                    </div>
                    <div class="tab-action-row">
                        <ui-button variant="secondary" :disabled="!metadata.globalGridActive" @click="edit(metadata.globalGridId)"><i class="fas fa-edit" aria-hidden="true"></i> <span>{{ $t('editGlobalGrid') }}</span></ui-button>
                        <span class="tab-action-description">{{ $t('editGlobalGridDescription') }}</span>
                    </div>
                    <div class="tab-action-row">
                        <ui-button variant="secondary" :disabled="!metadata.globalGridActive" @click="resetGlobalGrid({confirm: true, reload: true})"><i class="fas fa-undo" aria-hidden="true"></i> <span>{{ $t('resetGlobalGridToDefault') }}</span></ui-button>
                        <span class="tab-action-description">{{ $t('resetGlobalGridDescription') }}</span>
                    </div>
                </div>
            </div>

            <div v-if="currentTab === TABS.TAB_HOME_GRID" class="ui-card tab-panel">
                <h1>{{ $t('homeGrid') }}</h1>
                <p>{{ $t('homeGridDescription') }}</p>
                <label class="ui-label" for="selectHomeGrid">{{ $t('selectHomeGrid') }}</label>
                <select id="selectHomeGrid" class="home-grid-select" v-model="metadata.homeGridId" @change="homeGridChanged">
                    <option :value="null">{{ $t('noneAlwaysOpenLastOpenedGrid') }}</option>
                    <option v-for="elem in graphList" :value="elem.grid.id">{{elem.grid.label | extractTranslation}}</option>
                </select>
                <div class="ui-checkbox home-grid-checkbox">
                    <input id="toHomeAfterSelect" type="checkbox" v-model="metadata.toHomeAfterSelect" @change="homeGridChanged"/>
                    <label for="toHomeAfterSelect">{{ $t('navigateToHomeGridAfterSelectingAnElement') }}</label>
                </div>
                <p class="ui-hint"><i class="fas fa-check" aria-hidden="true"></i> {{ $t('changesAreSavedAutomatically') }}</p>
            </div>

            <template v-if="currentTab === TABS.TAB_BACKUP_RESTORE">
                <div class="ui-card tab-panel">
                    <h1>{{ $t('save') }}</h1>
                    <div class="tab-action-list">
                        <div class="tab-action-row">
                            <ui-button variant="secondary" :disabled="grids.length === 0" @click="exportBackup()"><i class="fas fa-download" aria-hidden="true"></i> <span>{{ $t('exportBackupToFile') }}</span></ui-button>
                            <span class="tab-action-description">{{ $t('exportBackupToFileDescription') }}</span>
                        </div>
                        <div class="tab-action-row">
                            <ui-button variant="secondary" :disabled="grids.length === 0" @click="exportCustom()"><i class="fas fa-file-export" aria-hidden="true"></i> <span>{{ $t('saveCustomDataToFile') }}</span></ui-button>
                            <span class="tab-action-description">{{ $t('saveCustomDataToFileDescription') }}</span>
                        </div>
                        <div class="tab-action-row">
                            <ui-button variant="secondary" :disabled="grids.length === 0" @click="pdfModal.show = true"><i class="far fa-file-pdf" aria-hidden="true"></i> <span>{{ $t('saveGridsToPdfGrids') }}</span></ui-button>
                            <span class="tab-action-description">{{ $t('saveGridsToPdfDescription') }}</span>
                        </div>
                    </div>
                </div>
                <div class="ui-card tab-panel">
                    <h1>{{ $t('restore') }}</h1>
                    <div class="tab-action-list">
                        <div class="tab-action-row">
                            <ui-button variant="secondary" @click="importBackup()"><i class="fas fa-upload" aria-hidden="true"></i> <span>{{ $t('restoreBackupFromFile') }}</span></ui-button>
                            <span class="tab-action-description">{{ $t('restoreBackupFromFileDescription') }}</span>
                        </div>
                        <div class="tab-action-row">
                            <ui-button variant="secondary" @click="importModal.show = true"><i class="fas fa-file-import" aria-hidden="true"></i> <span>{{ $t('importCustomDataFromFile') }}</span></ui-button>
                            <span class="tab-action-description">{{ $t('importCustomDataFromFileDescription') }}</span>
                        </div>
                    </div>
                </div>
                <div class="ui-card tab-panel">
                    <h1>{{ $t('reset') }}</h1>
                    <div class="tab-action-list">
                        <div class="tab-action-row">
                            <ui-button variant="secondary" :disabled="grids.length === 0" @click="resetData()"><i class="fas fa-minus-circle" aria-hidden="true"></i> <span>{{ $t('resetToDefaultConfig') }}</span></ui-button>
                            <span class="tab-action-description">{{ $t('resetToDefaultConfigDescription') }}</span>
                        </div>
                    </div>
                </div>
            </template>
        </div>

        <no-grids-page v-if="graphList && graphList.length === 0 && !showLoading" :restore-backup-handler="importBackup" :import-custom-handler="() => importModal.show = true" :reset-global-grid="this.resetGlobalGrid"></no-grids-page>
        <grid-link-modal v-if="linkModal.show" :grid-from-prop="linkModal.gridFrom" :grid-to-prop="linkModal.gridTo" @close="linkModal.show = false" @reload="reload(linkModal.gridFrom.id)"></grid-link-modal>
        <export-pdf-modal v-if="pdfModal.show" :grids-data="grids" :print-grid-id="pdfModal.printGridId" :metadata="metadata" @close="pdfModal.show = false; pdfModal.printGridId = null;"></export-pdf-modal>
        <export-modal v-if="backupModal.show" :grids-data="grids" :export-options="backupModal.exportOptions" @close="backupModal.show = false"></export-modal>
        <ui-modal v-if="deleteModal.show" :title="i18nService.t('CONFIRM_DELETE_GRID', deleteModalGridLabel)" icon="fas fa-exclamation-triangle" @close="closeDeleteModal">
            <p>{{ i18nService.t('deleteGridExplanation', deleteModalGridLabel) }}</p>
            <div class="ui-info-box delete-modal-tip">
                <i class="fas fa-info-circle ui-info-icon" aria-hidden="true"></i>
                <div>
                    <p class="ui-info-text">{{ $t('deleteGridExportTip') }}</p>
                    <ui-button variant="secondary" small @click="exportBeforeDelete"><i class="fas fa-file-export" aria-hidden="true"></i> <span>{{ $t('export') }}</span></ui-button>
                </div>
            </div>
            <template #footer>
                <ui-button variant="secondary" @click="closeDeleteModal">{{ $t('cancel') }}</ui-button>
                <ui-button variant="secondary" @click="confirmDeleteGrid"><i class="far fa-trash-alt" aria-hidden="true"></i> <span>{{ $t('delete') }}</span></ui-button>
            </template>
        </ui-modal>
        <import-modal v-if="importModal.show" @close="importModal.show = false" :reload-fn="reload"></import-modal>
        <div class="bottom-spacer"></div>
    </div>
</template>

<script>
    import $ from '../../js/externals/jquery.js';
    import {dataService} from "../../js/service/data/dataService";
    import {GridData} from "../../js/model/GridData.js";
    import {Router} from "../../js/router";
    import {modelUtil} from "../../js/util/modelUtil";
    import {i18nService} from "../../js/service/i18nService";
    import {constants} from "../../js/util/constants";
    import HeaderIcon from '../../vue-components/components/headerIcon.vue'
    import {gridUtil} from "../../js/util/gridUtil";
    import {messageUtil} from "../../js/util/messageUtil";
    import Accordion from "../components/accordion.vue";
    import {imageUtil} from "../../js/util/imageUtil";
    import GridLinkModal from "../modals/gridLinkModal.vue";
    import ExportPdfModal from "../modals/exportPdfModal.vue";
    import {MainVue} from "../../js/vue/mainVue";
    import {MetaData} from "../../js/model/MetaData.js";
    import {localStorageService} from "../../js/service/data/localStorageService.js";
    import {util} from "../../js/util/util.js";
    import ExportModal from "../modals/exportModal.vue";
    import ImportModal from "../modals/importModal.vue";
    import NoGridsPage from "../components/noGridsPage.vue";
    import {GridActionNavigate} from "../../js/model/GridActionNavigate.js";
    import { urlParamService } from '../../js/service/urlParamService';
    import { GridImage } from '../../js/model/GridImage';
    import NavTabs from '../components/nav-tabs.vue';
    import UiButton from '../components/ui-button.vue';
    import UiInput from '../components/ui-input.vue';
    import UiModal from '../components/ui-modal.vue';

    let ORDER_MODE_KEY = "AG_ALLGRIDS_ORDER_MODE_KEY";
    let TABS = {
        TAB_ALL_GRIDS: 'allGrids',
        TAB_GLOBAL_GRID: 'globalGrid',
        TAB_HOME_GRID: 'homeGrid',
        TAB_BACKUP_RESTORE: 'backupRestore'
    };
    let SELECT_VALUES = {
        CONNECTED_GRIDS: 'CONNECTED_GRIDS',
        NOT_REACHABLE_GRIDS: 'NOT_REACHABLE_GRIDS',
        ALL_GRIDS: 'ALL_GRIDS'
    };
    let ORDER_VALUES = {
        ALPHABET: 'ALPHABET',
        CONNECTION_COUNT: 'CONNECTION_COUNT'
    };

    let vueApp = null;
    let openMenuTrigger = null;
    let openMenuOffsetX = 0;
    let vueConfig = {
        components: {
            NoGridsPage, ImportModal, ExportModal, ExportPdfModal, GridLinkModal, Accordion, HeaderIcon, NavTabs, UiButton, UiInput, UiModal},
        data() {
            return {
                metadata: null,
                grids: null,
                graphList: [],
                selectedGraphElement: null,
                newLabel: {},
                showLoading: true,
                SELECT_VALUES: SELECT_VALUES,
                ORDER_VALUES: ORDER_VALUES,
                TABS: TABS,
                currentTab: TABS.TAB_ALL_GRIDS,
                searchText: '',
                selectValue: null,
                orderValue: localStorageService.get(ORDER_MODE_KEY) || ORDER_VALUES.ALPHABET,
                linkModal: {
                    show: false,
                    gridFrom: null,
                    gridTo: null
                },
                pdfModal: {
                    show: false,
                    printGridId: null
                },
                backupModal: {
                    show: false,
                    exportOptions: {}
                },
                importModal: {
                    show: false
                },
                deleteModal: {
                    show: false,
                    gridId: null
                },
                i18nService: i18nService,
                currentLanguage: i18nService.getContentLang(),
                imageUtil: imageUtil
            };
        },
        methods: {
            importBackup() {
                document.getElementById('inputFileBackup').click();
            },
            setSelectedGraphElement(element, dontScroll) {
                if (!element) return;
                this.selectedGraphElement = element;
                this.newLabel = JSON.parse(JSON.stringify(this.selectedGraphElement.grid.label));
                this.reinitContextMenu();
                this.metadata.lastOpenedGridId = element.grid.id;
                dataService.saveMetadata(this.metadata);
                if (!dontScroll) {
                    $(".all-grids-view").animate({scrollTop: 0}, 200);
                }
            },
            reinitContextMenu() {
                initGridOptions();
            },
            orderChanged() {
                localStorageService.save(ORDER_MODE_KEY, this.orderValue);
                this.reinitContextMenu();
            },
            deleteGrid: function (id) {
                this.deleteModal.gridId = id;
                this.deleteModal.show = true;
            },
            closeDeleteModal() {
                this.deleteModal.show = false;
                this.deleteModal.gridId = null;
            },
            confirmDeleteGrid() {
                let id = this.deleteModal.gridId;
                this.closeDeleteModal();
                if (!id) {
                    return;
                }
                log.debug('delete: ' + id);
                dataService.deleteGrid(id).then(() => {
                    this.reload();
                });
            },
            exportBeforeDelete() {
                let id = this.deleteModal.gridId;
                this.closeDeleteModal();
                this.exportCustom(id);
            },
            addGrid: function () {
                var existingNames = this.grids.map(grid => i18nService.getTranslation(grid.label));
                var gridData = new GridData({
                    label: i18nService.getTranslationObject(modelUtil.getNewName('newGrid', existingNames)),
                    gridElements: []
                });
                dataService.saveGrid(gridData).then(() => {
                    return this.reload(gridData.id);
                }).then(() => {
                    $('#gridName').focus();
                });
            },
            isSelectedGraphElement(elem) {
                return !!this.selectedGraphElement && this.selectedGraphElement.grid.id === elem.grid.id;
            },
            isLabelDuplicate: function (label) {
                return !label || this.grids.map(g => i18nService.getTranslation(g.label)).filter(l => l === label).length > 0;
            },
            saveGridLabel() {
                this.selectedGraphElement.grid.label = JSON.parse(JSON.stringify(this.newLabel));
                dataService.updateGrid(this.selectedGraphElement.grid.id, {
                    label: this.newLabel
                });
            },
            show(gridId) {
                Router.toGrid(gridId);
            },
            edit(gridId) {
                Router.toEditGrid(gridId);
            },
            clone(gridId) {
                var thiz = this;
                dataService.getGrid(gridId).then(grid => {
                    let clonedGrid = grid.clone();
                    dataService.saveGrid(clonedGrid).then(() => {
                        thiz.reload(clonedGrid.id);
                    });
                })
            },
            exportBackup() {
                dataService.downloadBackupToFile();
            },
            exportCustom(gridId) {
                if (gridId) {
                    this.backupModal.exportOptions.gridId = gridId;
                } 
                this.backupModal.show = true;
            },
            exportToPdf(gridId) {
                this.pdfModal.printGridId = gridId;
                this.pdfModal.show = true;
            },
            importBackupFromFile: async function (event) {
                let importFile = event && event.target && event.target.files[0] ? event.target.files[0] : null;
                let name = importFile ? importFile.name : '';
                if (!name) {
                    return;
                }
                if (this.grids.length > 0 && !confirm(i18nService.t('CONFIRM_IMPORT_BACKUP', name))) {
                    this.resetFileInput(event);
                    return;
                }

                let importData = await dataService.importBackupUploadedFile(importFile, (progress, text) => {
                    MainVue.showProgressBar(progress, {
                        text: text
                    });
                });

                // Show success message and reload on close
                await messageUtil.showImportSuccess(importData, () => {
                    this.resetFileInput(event);
                    this.reload();
                });
            },
            reload: function (openGridId) {
                let thiz = this;
                return dataService.getMetadata().then(metadata => {
                    thiz.metadata = JSON.parse(JSON.stringify(metadata));
                    return dataService.getGrids();
                }).then(grids => {

                    /*
                    //test script for examining elements with image data (not links) and finding grids that refer to another one
                    for(let grid of grids) {
                        for (let elem of grid.gridElements) {
                            if(elem.image && elem.image.data) {
                                log.warn(JSON.stringify(grid.label) + " --> " + JSON.stringify(elem.label))
                            }
                            for(let action in elem.actions) {
                                if(action.toGridId === "grid-data-1661934788261-462") {
                                    log.warn("!!!!!!!!!!" + JSON.stringify(grid.label) + " --> " + JSON.stringify(elem.label))
                                }
                            }
                        }
                    }*/

                    /*
                    // reduce image file sizes of all grids
                    // remove 150px default maxWidth in imageUtil before and use image/jpg as default mimeType to convert in imageUtil.getBase64FromImg:
                    // let data = canvas.toDataURL('image/jpeg', quality);
                    // use dataService.getGrids(true); above to get all image data

                    let imageList = [];
                    let reduced = [];
                    let diffs = [];
                    for (let grid of grids) {
                        for (let element of grid.gridElements) {
                            if (element.image && element.image.data) {
                                imageList.push(element.image.data);
                                let reducedImg = await imageUtil.convertBase64(element.image.data);
                                reduced.push(reducedImg);
                                diffs.push((element.image.data.length - reducedImg.length) / 1024);
                                element.image.data = reducedImg;
                            }
                        }
                        // await dataService.saveGrid(grid);
                    }
                    imageList.sort((a,z) => z.length - a.length);
                    log.warn(imageList);
                    log.warn(reduced);
                    log.warn(diffs);
                    log.warn("totally reduced kBytes: ", diffs.reduce((partialSum, a) => partialSum + a, 0));
                    */

                    thiz.selectedGraphElement = null;
                    thiz.grids = JSON.parse(JSON.stringify(grids)); //hack because otherwise vueJS databinding sometimes does not work;
                    thiz.showLoading = false;
                    thiz.graphList = gridUtil.getGraphList(thiz.grids, thiz.metadata.globalGridId);
                    let gridToOpen = openGridId || thiz.metadata.lastOpenedGridId;
                    thiz.setSelectedGraphElement(thiz.graphList.filter(graphItem => graphItem.grid.id === gridToOpen)[0] || thiz.graphList[0], true);
                    return Promise.resolve();
                });
            },
            onWheelWhileMenuOpen(event) {
                let menu = $('.manage-grids-actions-menu:visible');
                if (!menu.length || !openMenuTrigger || !event.originalEvent) {
                    return;
                }
                // scroll the page and keep the open menu attached to its "Actions" button
                event.preventDefault();
                this.$el.scrollTop += event.originalEvent.deltaY;
                let buttonRect = openMenuTrigger[0].getBoundingClientRect();
                let tabsRect = this.$el.querySelector('.ui-tabs').getBoundingClientRect();
                if (buttonRect.top < tabsRect.bottom || buttonRect.bottom > window.innerHeight) {
                    openMenuTrigger.contextMenu('hide');
                    return;
                }
                positionActionsMenu(menu, openMenuTrigger);
            },
            onPullUpdate() {
                let id = this.selectedGraphElement ? this.selectedGraphElement.grid.id : null;
                this.reload(id);
            },
            async resetData() {
                if (confirm(i18nService.t('doYouReallyWantToResetConfig'))) {
                    this.showLoading = true;
                    await dataService.resetUserData();
                    this.reload();
                }
            },
            async deleteImages() {
                if (confirm(i18nService.t('doYouReallyWantDeleteAllImages'))) {
                    MainVue.showProgressBar(10, {
                        text: i18nService.t('retrievingGrids')
                    });
                    let allGrids = await dataService.getGrids(true, true);
                    MainVue.showProgressBar(50, {
                        text: i18nService.t('Deleting images and saving grids ...')
                    });
                    for (let grid of allGrids) {
                        for (let element of grid.gridElements) {
                            element.image = new GridImage();
                        }
                    }
                    await dataService.saveGrids(allGrids);
                    MainVue.showProgressBar(100);
                }
            },
            setGlobalGridActive(active) {
                if (!this.hasGlobalGrid) {
                    return this.resetGlobalGrid({reload: true});
                }
                this.metadata.globalGridActive = active;
                dataService.saveMetadata(this.metadata);
            },
            async homeGridChanged() {
                dataService.saveMetadata(this.metadata);
                if (this.metadata.homeGridId) {
                    // change nav action of first global grid element ("home")
                    let globalGrid = await dataService.getGlobalGrid();
                    if (globalGrid) {
                        let navActions = gridUtil.getActionsOfType(globalGrid.gridElements[0], GridActionNavigate.getModelName());
                        if (navActions.length > 0) {
                            navActions[0].navType = GridActionNavigate.NAV_TYPES.TO_HOME;
                            await dataService.saveGrid(globalGrid);
                        }
                    }

                }
            },
            resetGlobalGrid(options) {
                options = options || {};
                if (options.confirm) {
                    if (!confirm(i18nService.t('doYouReallyWantResetGlobalGrid'))) {
                        return;
                    }
                }
                return dataService.getGlobalGrid(true).then(existingGlobal => {
                    return existingGlobal ? dataService.deleteGrid(existingGlobal.id) : Promise.resolve();
                }).then(() => {
                    let globalGrid = gridUtil.generateGlobalGrid(null, {
                        convertToLowercase: options.convertToLowercase
                    });
                    this.metadata.globalGridId = globalGrid.id;
                    this.metadata.globalGridActive = true;
                    this.metadata.globalGridHeightPercentage = new MetaData().globalGridHeightPercentage;
                    return dataService.saveGrid(globalGrid);
                }).then(() => {
                    return dataService.saveMetadata(this.metadata);
                }).then(() => {
                    if (options.reload) {
                        this.reload();
                    }
                    return Promise.resolve();
                });
            },
            resetFileInput(event) {
                var $el = $(event.target); //reset file input
                $el.wrap('<form>').closest('form').get(0).reset();
                $el.unwrap();
            },
            async updateAllThumbnails() {
                if (!confirm(i18nService.t('updateGridThumbnailsConfirm'))) {
                    return;
                }
                let totalSize = 0;
                let cancelled = false;
                dataService.getGrids(false, true).then(async grids => {
                    let index = 0;
                    MainVue.showProgressBar(0, {
                        header: i18nService.t("updateGridThumbnails"),
                        text: i18nService.t("generatingThumbnails"),
                        closable: true,
                        cancelFn: () => {
                            cancelled = true;
                        }
                    });
                    for (const gridShort of grids) {
                        if (cancelled) {
                            Router.toManageGrids();
                            return;
                        }
                        let loadPromise = new Promise(resolve => {
                            $(document).on(constants.EVENT_GRID_LOADED, resolve);
                        });
                        Router.toGrid(gridShort.id, {skipThumbnailCheck: true});
                        await loadPromise;
                        await util.sleep(100);
                        await updateScreenshot(gridShort.id);
                        if (cancelled) {
                            urlParamService.removeParam("skipThumbnailCheck");
                            Router.toManageGrids();
                            return;
                        }
                        index++;
                        MainVue.showProgressBar(Math.round(index / grids.length * 100), {
                            header: i18nService.t("updateGridThumbnails"),
                            text: i18nService.t("generatingThumbnails"),
                            closable: true,
                            cancelFn: () => {
                                cancelled = true;
                            }
                        });
                    }
                    urlParamService.removeParam("skipThumbnailCheck");
                    log.info(`saved all thumbnails with total size of ${totalSize / 1024}kB`);
                    Router.toManageGrids();
                    setTimeout(() => {
                        MainVue.setTooltip(i18nService.t("updatedAllThumbnails"), {timeout: 20000, msgType: "success"});
                    }, 500);
                });

                async function updateScreenshot(gridId) {
                    let grid = await dataService.getGrid(gridId);
                    await imageUtil.allImagesLoaded();
                    let screenshot = await imageUtil.getScreenshot("#grid-container");
                    log.info(`save screenshot for: ${i18nService.getTranslation(grid.label)}, size: ${screenshot.length / 1024}kB`);
                    totalSize += screenshot.length;
                    let thumbnail = {
                        data: screenshot,
                        shouldUpdate: false
                    };
                    grid.thumbnail = thumbnail;
                    await dataService.updateGrid(grid.id, {
                        thumbnail: thumbnail
                    });
                }
            }
        },
        computed: {
            deleteModalGridLabel: function () {
                let grid = this.grids ? this.grids.filter(g => g.id === this.deleteModal.gridId)[0] : null;
                return grid ? i18nService.getTranslation(grid.label) : '';
            },
            gridNameError: function () {
                if (!this.selectedGraphElement) {
                    return '';
                }
                let label = this.newLabel[this.currentLanguage];
                if (!label || !label.trim()) {
                    return i18nService.t('gridNameMustNotBeEmpty');
                }
                let ownLabel = i18nService.getTranslation(this.selectedGraphElement.grid.label);
                if (label !== ownLabel && this.isLabelDuplicate(label)) {
                    return i18nService.t('gridNameAlreadyExists');
                }
                return '';
            },
            headerDetails: function() {
                return this.selectedGraphElement ? i18nService.t('detailsForGridX', `"${i18nService.getTranslation(this.selectedGraphElement.grid.label)}"`) :'';
            },
            connectedGridsOptionLabel: function() {
                return this.selectedGraphElement ? i18nService.t('gridsConnectedWithX', i18nService.getTranslation(this.selectedGraphElement.grid.label)) : '';
            },
            hasGlobalGrid: function() {
                if (!this.grids || !this.metadata) {
                    return false
                }
                return this.metadata.globalGridId && !!this.grids.filter(g => g.id === this.metadata.globalGridId)[0];
            },
            graphElemsToShow: function () {
                if (!this.graphList || !this.selectedGraphElement) {
                    return [];
                }
                let elems = [];
                switch (this.selectValue) {
                    case this.SELECT_VALUES.CONNECTED_GRIDS:
                        elems = this.selectedGraphElement.allRelatives;
                        break;
                    case this.SELECT_VALUES.NOT_REACHABLE_GRIDS:
                        elems = this.graphList.filter(e => e.parents.length === 0 && e.grid.id !== this.metadata.homeGridId);
                        break;
                    case this.SELECT_VALUES.ALL_GRIDS:
                        elems = this.graphList;
                        break;
                }
                switch (this.orderValue) {
                    case this.ORDER_VALUES.ALPHABET:
                        elems = gridUtil.sortGridsByLabel(elems);
                        break;
                    case this.ORDER_VALUES.CONNECTION_COUNT:
                        elems = elems = elems.sort((a, b) => b.allRelatives.length - a.allRelatives.length);
                        break;
                }
                let search = this.searchText.trim().toLowerCase();
                if (search) {
                    elems = elems.filter(e => i18nService.getTranslation(e.grid.label).toLowerCase().includes(search));
                }
                return gridUtil.sortGridsByHomeId(elems, this.metadata.homeGridId);
            }
        },
        created() {
            let thiz = this;
            $(document).on(constants.EVENT_DB_PULL_UPDATED, thiz.onPullUpdate);
            $(document).on('wheel.manageGridsMenu', '#context-menu-layer, .manage-grids-actions-menu', thiz.onWheelWhileMenuOpen);
        },
        mounted: function () {
            let thiz = this;
            vueApp = thiz;
            thiz.selectValue = this.SELECT_VALUES.ALL_GRIDS;
            thiz.reload().then(() => {
                this.reinitContextMenu();
            });
            window.deleteImages = this.deleteImages;
        },
        beforeDestroy() {
            $(document).off(constants.EVENT_DB_PULL_UPDATED, this.onPullUpdate);
            $(document).off('wheel.manageGridsMenu');
            $.contextMenu('destroy');
        }
    };

    function getMenuOffsetX($trigger, pageX, pageY) {
        // horizontal mouse position within the button, 0 (= left edge) if opened by keyboard
        let offset = $trigger.offset();
        let x = pageX - offset.left;
        let y = pageY - offset.top;
        let isInside = x >= 0 && x <= $trigger.outerWidth() && y >= 0 && y <= $trigger.outerHeight();
        return isInside ? x : 0;
    }

    function positionActionsMenu($menu, $trigger) {
        // open below the button where it was clicked, above the button if there is not enough space below
        const GAP = 4;
        let offset = $trigger.offset();
        let viewTop = $(window).scrollTop();
        let viewBottom = viewTop + $(window).height();
        let viewRight = $(window).scrollLeft() + $(window).width();
        let menuHeight = $menu.outerHeight();
        let top = offset.top + $trigger.outerHeight() + GAP;
        if (top + menuHeight > viewBottom) {
            let topAbove = offset.top - menuHeight - GAP;
            top = topAbove >= viewTop ? topAbove : Math.max(viewTop, viewBottom - menuHeight - GAP);
        }
        let left = Math.max(0, Math.min(offset.left + openMenuOffsetX, viewRight - $menu.outerWidth() - GAP));
        $menu.css({top: top, left: left});
    }

    function initGridOptions() {
        $.contextMenu('destroy');

        $.contextMenu({
            selector: '.gridOptions',
            trigger: 'left',
            zIndex: 10,
            className: 'manage-grids-actions-menu',
            position: function (opt, x, y) {
                openMenuOffsetX = getMenuOffsetX(opt.$trigger, x, y);
                positionActionsMenu(opt.$menu, opt.$trigger);
            },
            events: {
                show: function (opt) {
                    openMenuTrigger = opt.$trigger;
                },
                hide: function () {
                    openMenuTrigger = null;
                }
            },
            build: function ($trigger) {
                let gridId = $trigger.attr('data-grid-id');
                let selectedLabel = vueApp.selectedGraphElement ? i18nService.getTranslation(vueApp.selectedGraphElement.grid.label) : '';
                let items = {
                    CONTEXT_SHOW: {
                        name: i18nService.t('open'),
                        icon: "far fa-eye"
                    },
                    CONTEXT_EDIT: {
                        name: i18nService.t('edit'),
                        icon: "far fa-edit"
                    },
                    CONTEXT_DUPLICATE: {
                        name: i18nService.t('clone'),
                        icon: "far fa-clone"
                    },
                    CONTEXT_EXPORT: {
                        name: i18nService.t('export'),
                        icon: "fas fa-file-export"
                    },
                    CONTEXT_EXPORT_PDF: {
                        name: i18nService.t('saveAsPdf'),
                        icon: "far fa-file-pdf"
                    }
                };
                if (vueApp.selectValue !== vueApp.SELECT_VALUES.CONNECTED_GRIDS) {
                    items.CONTEXT_CONNECT = {
                        name: i18nService.t('connectXWithThisGrid', selectedLabel),
                        icon: "fas fa-external-link-alt"
                    };
                }
                items.SEP1 = "---------";
                items.CONTEXT_DELETE = {
                    name: i18nService.t('delete'),
                    icon: "far fa-trash-alt"
                };
                return {
                    callback: function (key) {
                        handleContextMenu(key, gridId);
                    },
                    items: items
                };
            }
        });

        function handleContextMenu(key, gridId) {
            switch (key) {
                case "CONTEXT_CONNECT":
                    vueApp.linkModal.gridFrom = vueApp.selectedGraphElement.grid;
                    vueApp.linkModal.gridTo = vueApp.grids.filter(g => g.id === gridId)[0];
                    vueApp.linkModal.show = true;
                    break;
                case "CONTEXT_SHOW":
                    vueApp.show(gridId);
                    break;
                case "CONTEXT_EDIT":
                    vueApp.edit(gridId);
                    break;
                case "CONTEXT_DUPLICATE":
                    vueApp.clone(gridId);
                    break;
                case "CONTEXT_DELETE":
                    vueApp.deleteGrid(gridId);
                    break;
                case "CONTEXT_EXPORT":
                    vueApp.exportCustom(gridId);
                    break;
                case "CONTEXT_EXPORT_PDF":
                    vueApp.exportToPdf(gridId);
                    break;
            }
        }
    }

    export default vueConfig;
</script>

<style scoped>
    h1 {
        margin-top: 1.5em;
        margin-bottom: 0.5em;
    }

    /* keep tabs visible while scrolling */
    .all-grids-view > .container-fluid {
        position: sticky;
        top: 0;
        z-index: 102;
        background-color: white;
    }

    .all-grids-view li {
        list-style-type: none;
    }

    .all-grids-view a {
        font-size: 1.2em;
    }

    .details-panel {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 1em;
        margin-top: 1.5em;
    }

    .details-panel h1 {
        margin: 0;
        text-align: center;
    }

    .details-top {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 1em;
        width: 100%;
    }

    .details-thumbnail {
        box-sizing: border-box;
        height: 260px;
        max-width: 100%;
        object-fit: contain;
        border: 3px solid #337ab7;
        border-radius: 6px;
    }

    .details-info {
        width: 100%;
        max-width: 520px;
    }

    .details-hint {
        margin-bottom: 0.5em;
        text-align: center;
    }

    .details-name-row {
        display: flex;
        gap: 0.75em;
        align-items: center;
    }

    .details-name-row input {
        flex: 1 1 auto;
        min-width: 0;
        margin-bottom: 0;
    }

    .details-name-row .ui-btn {
        flex-shrink: 0;
        white-space: nowrap;
    }

    .details-name-error {
        margin-top: 0.5em;
    }

    .details-actions {
        display: flex;
        flex-wrap: wrap;
        gap: 0.75em;
        align-items: center;
        justify-content: center;
    }

    .grid-list-panel {
        margin-top: 2.5em;
    }

    .grid-list-header {
        display: flex;
        flex-wrap: wrap;
        gap: 0.75em;
        align-items: center;
        margin-bottom: 1em;
    }

    .grid-list-title {
        flex: 1 1 auto;
    }

    .grid-list-title h1 {
        margin: 0;
    }

    .grid-list-filter,
    .grid-cards {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 1.5em;
        padding: 0 1em;
    }

    .grid-list-filter {
        padding: 1em;
        margin-bottom: 1.5em;
        background-color: #f4f4f4;
        border-radius: 6px;
    }

    .grid-list-filter select {
        width: 100%;
        height: 42px;
        margin-bottom: 0;
    }

    .grid-list-filter input {
        margin-bottom: 0;
    }

    .grid-cards {
        margin: 0;
    }

    .grid-card {
        display: flex;
        flex-direction: column;
        gap: 0.75em;
        margin: 0;
        padding: 12px;
    }

    .grid-card.selected {
        box-shadow: 0 0 0 2px #337ab7;
    }

    .all-grids-view .grid-card-select {
        display: flex;
        flex-direction: column;
        gap: 0.5em;
        font-size: 1em;
        color: #222;
        text-decoration: none;
    }

    .grid-card-header {
        display: flex;
        align-items: center;
        gap: 0.5em;
        min-height: 28px;
    }

    .grid-card-name {
        flex: 1 1 auto;
        overflow: hidden;
        white-space: nowrap;
        text-overflow: ellipsis;
        font-weight: bold;
    }

    .grid-card-badge {
        flex-shrink: 0;
        padding: 0 8px;
        font-size: 13px;
        color: #337ab7;
        border: 1px solid #337ab7;
        border-radius: 14px;
        background-color: white;
    }

    .grid-card-thumbnail {
        display: block;
        width: 100%;
        height: auto;
        border: 1px solid lightgray;
    }

    .grid-card-actions {
        width: 100%;
        margin-top: auto;
    }

    @media (max-width: 1100px) {
        .grid-list-filter,
        .grid-cards {
            grid-template-columns: repeat(2, minmax(0, 1fr));
        }
    }

    .delete-modal-tip {
        margin-bottom: 0;
    }

    .tab-panel {
        margin-top: 1.5em;
    }

    .tab-panel h1 {
        margin-top: 0;
    }

    .tab-action-list {
        display: flex;
        flex-direction: column;
        gap: 0.75em;
    }

    .tab-action-row {
        display: grid;
        grid-template-columns: minmax(0, 420px) minmax(0, 1fr);
        gap: 1.5em;
        align-items: center;
    }

    .tab-action-row .ui-btn {
        width: 100%;
    }

    .tab-action-description {
        color: #555;
    }

    .home-grid-select {
        width: 100%;
        max-width: 480px;
        height: 42px;
    }

    .home-grid-checkbox {
        margin-top: 0.5em;
    }

    @media (max-width: 1100px) {
        .tab-action-row {
            grid-template-columns: minmax(0, 1fr);
            gap: 0.25em;
        }
    }

    /* Smaller than tablet */
    @media (max-width: 850px) {
        .grid-list-filter,
        .grid-cards {
            grid-template-columns: minmax(0, 1fr);
        }

        .all-grids-view a {
            font-size: 1.3em;
            margin-top: 1.5em;
        }
    }
</style>

<style>
    /* "Actions" menu of the grid cards (rendered by jQuery contextMenu outside of this component, therefore not scoped) */
    .manage-grids-actions-menu.context-menu-list {
        margin: 0;
        padding: 4px;
        border: none;
        border-radius: 6px;
        box-shadow: 0 6px 16px rgba(0, 0, 0, 0.2);
    }

    .manage-grids-actions-menu .context-menu-item {
        margin: 0;
        padding-top: 6px;
        padding-bottom: 6px;
        border-radius: 4px;
        font-size: 15px;
        line-height: 22px;
        color: #222;
    }

    .manage-grids-actions-menu .context-menu-item.context-menu-hover {
        color: #222;
        background-color: #e7f1fb;
        box-shadow: inset 3px 0 0 #337ab7;
    }

    .manage-grids-actions-menu .context-menu-item.context-menu-separator {
        margin: 4px 0;
        padding: 0;
        border-radius: 0;
    }

    .manage-grids-actions-menu .context-menu-item.context-menu-icon.context-menu-icon--fa5 > i,
    .manage-grids-actions-menu .context-menu-item.context-menu-icon.context-menu-icon--fa5.context-menu-hover > i {
        top: 50%;
        transform: translateY(-50%);
        color: #337ab7;
    }
</style>
