<template>

  <q-dialog v-model='model' persistent>
    <q-card style="min-width: 800px">

      <q-banner inline-actions style="min-height: 0;" class="bg-primary text-white dense no-padding">
        <div class="text-h6">
          Parameter Information for {{ store.getters.node_name(props.nodeNumber) }}
        </div>
        <template v-slot:action>
          <q-btn color="cyan-1" size="sm" text-color="black"
            label="manage Module Descriptor" @click="clickManageModuleDescriptor()"/>
          <q-btn flat color="white" size="md" label="Close" v-close-popup/>
        </template>
      </q-banner>

      <q-card-section style="max-height: 80vh" class="scroll no-margin q-py-none">

        <q-card inline flat class="no-margin q-py-none row">
          <q-card inline class="q-pa-xs" flat style="width: 330px">

            <node-parameter Name="Module"
                            :Value="store.state.nodes[props.nodeNumber].moduleName">
            </node-parameter>
            <node-parameter Name="Node Number"
                            :Value=store.state.nodes[props.nodeNumber].nodeNumber>
            </node-parameter>
            <node-parameter Name="Events Currently Stored"
                            :Value=store.state.nodes[props.nodeNumber].eventCount>
            </node-parameter>
            <node-parameter Name="Producer"
                            :Value=store.state.nodes[props.nodeNumber].producer>
            </node-parameter>
            <node-parameter Name="Consumer"
                            :Value=store.state.nodes[props.nodeNumber].consumer>
            </node-parameter>
            <node-parameter Name="Consume own Events"
                            :Value=store.state.nodes[props.nodeNumber].coe>
            </node-parameter>
            <node-parameter Name="Supports Bootloading"
                            :Value=store.state.nodes[props.nodeNumber].bootloader>
            </node-parameter>
            <node-parameter Name="FLiM"
                            :Value=store.state.nodes[props.nodeNumber].flim>
            </node-parameter>
            <node-parameter Name="VLCB"
                            :Value=store.state.nodes[props.nodeNumber].VLCB>
            </node-parameter>
            <node-parameter Name="Node Variables"
                            :Value=store.state.nodes[props.nodeNumber].parameters[6]>
            </node-parameter>
            <node-parameter Name="Events Supported"
                            :Value=store.state.nodes[props.nodeNumber].parameters[4]>
            </node-parameter>
            <node-parameter Name="Event Variables"
                            :Value=store.state.nodes[props.nodeNumber].parameters[5]>
            </node-parameter>
          </q-card>

          <q-card inline class="q-pa-xs" flat style="width: 420px">
            <node-parameter Name="Module Manufacturer"
                            :Value="store.state.nodes[props.nodeNumber].moduleManufacturerName">
            </node-parameter>
            <node-parameter Name="Module Identifier"
                            :Value="store.state.nodes[props.nodeNumber].moduleIdentifier">
            </node-parameter>
            <node-parameter Name="Firmware Version"
              :Value=moduleVersionString>
            </node-parameter>
            <node-parameter Name="Firmware Processor Name"
              :Value="store.state.nodes[props.nodeNumber].firmwareProcessorName">
            </node-parameter>
            <node-parameter Name="Firmware Processor Type"
              :Value="store.state.nodes[props.nodeNumber].firmwareProcessorType">
            </node-parameter>
            <node-parameter Name="Module Descriptor Filename"
              :Value="moduleDescriptorFilename">
            </node-parameter>
            <node-parameter Name="CPU Manufacturer"
              :Value="store.state.nodes[props.nodeNumber].cpuManufacturerName">
            </node-parameter>
            <node-parameter Name="Physical CPU Device ID"
              :Value="store.state.nodes[props.nodeNumber].cpuDeviceID">
            </node-parameter>
            <node-parameter Name="Physical CPU Name"
              :Value="store.state.nodes[props.nodeNumber].cpuDeviceName">
            </node-parameter>
            <node-parameter Name="Physical CPU Type"
              :Value="store.state.nodes[props.nodeNumber].cpuDeviceType">
            </node-parameter>
            <node-parameter Name="Interface"
              :Value="store.state.nodes[props.nodeNumber].interfaceName">
            </node-parameter>
          </q-card>

        </q-card>

        <q-card flat style="min-height: 20px"/>
        <q-separator />
        <q-card flat style="min-height: 20px"/>

        <div class="text-body1">
          Raw node parameter values
        </div>

        <div class="q-pa-none row">
          <NodeParameterRaw
                        :nodeNumber = nodeNumber
                        :parameterIndex = i
                        v-for="(n, i) in (store.state.nodes[props.nodeNumber].parameters[0] + 1)"
                        :key = i>
          </NodeParameterRaw>
        </div>

      </q-card-section>

    </q-card>
  </q-dialog>

  <MDFDialog v-model='showMDFDialog'
    :nodeNumber = nodeNumber
  />


</template>


<script setup>

import {inject, onBeforeMount, onMounted, computed, watch, ref} from "vue";
import NodeParameter from "components/modules/common/NodeParameter"
import NodeParameterRaw from "components/modules/common/NodeParameterRaw"
import MDFDialog from "components/dialogs/MDFDialog";

const store = inject('store')
const showMDFDialog = ref(false)
const name = "NodeParametersDialog"

const props = defineProps({
  modelValue: { type: Boolean, required: true },
  nodeNumber: {type: Number, required: true }
})

const emit = defineEmits(['update:modelValue'])

const model = computed({
  get() { return props.modelValue },
  set(newValue) { emit('update:modelValue', newValue) }
})

const moduleVersionString  = computed(() => {
  try{
    let value = store.state.nodes[props.nodeNumber].moduleVersion
    if (store.state.nodes[props.nodeNumber].VLCB){
      return value + store.state.nodes[props.nodeNumber].parameters[20]
    } else {
      if (store.state.nodes[props.nodeNumber].parameters[20] == 0){
        return value
      } else {
       return value + " Beta " + store.state.nodes[props.nodeNumber].parameters[20]
      }
    }
  } catch { return null}
//  return store.state.nodes[props.nodeNumber].moduleDescriptorFilename
})

const moduleDescriptorFilename = computed(() => {
  try{
    return store.state.nodeDescriptors[props.nodeNumber].moduleDescriptorFilename
  } catch { return null}
//  return store.state.nodes[props.nodeNumber].moduleDescriptorFilename
})


onBeforeMount(() => {
})

onMounted(() => {
})


/*/////////////////////////////////////////////////////////////////////////////

Click event handlers

/////////////////////////////////////////////////////////////////////////////*/

const clickManageModuleDescriptor = () => {
  console.log(name + `: clickUpdateModuleDescriptor`)
  store.methods.request_matching_mdf_list(props.nodeNumber, "USER")
  store.methods.request_matching_mdf_list(props.nodeNumber, "SYSTEM")
  showMDFDialog.value = true
}




</script>

<style scoped>

</style>
