# sandbox_telemetry_parse — 2026-12-23 01:36:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8085768 lines=17546
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7887 |
| `process_role_sample` | 7887 |
| `store_fuse_start` | 1760 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 7887} |
| `chromeGpuPssKb` | {'int': 7887} |
| `chromeOtherPssKb` | {'int': 7887} |
| `chromeProcesses` | {'int': 7887} |
| `chromeProfiles` | {'int': 7887} |
| `chromeRendererMaxPssKb` | {'int': 7887} |
| `chromeRendererPssKb` | {'int': 7887} |
| `chromeRenderers` | {'int': 7887} |
| `chromeTabs` | {'int': 7887} |
| `chromeTabsProbedProfiles` | {'int': 7887} |
| `chromeUtilityPssKb` | {'int': 7887} |
| `desktopPssKb` | {'int': 7887} |
| `hostPssKb` | {'int': 7887} |
| `kind` | {'str': 7887} |
| `memAvailableKb` | {'int': 7887} |
| `memTotalKb` | {'int': 7887} |
| `otherPssKb` | {'int': 7887} |
| `processes` | {'int': 7887} |
| `pssFallbackProcesses` | {'int': 7887} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7887} |
| `boundedLogPssKb` | {'int': 7887} |
| `boxNodeOtherPssKb` | {'int': 7887} |
| `cookiePersistPssKb` | {'int': 7887} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7887} |
| `execDaemonWindowProcesses` | {'int': 7887} |
| `execDaemonWindowPssKb` | {'int': 7887} |
| `kind` | {'str': 7887} |
| `playwrightServerPssKb` | {'int': 7887} |
| `playwrightWorkerPssKb` | {'int': 7887} |
| `sandHostPssKb` | {'int': 7887} |
| `sessionSyncPssKb` | {'int': 7887} |
| `supervisorPssKb` | {'int': 7887} |
| `uaGovernorPssKb` | {'int': 7887} |
| `unrecognizedNodeProcesses` | {'int': 7887} |
| `unrecognizedNodePssKb` | {'int': 7887} |
| `webBotAuthPssKb` | {'int': 7887} |
| `windowRouterPssKb` | {'int': 7887} |
| `xfcePanelPssKb` | {'int': 7887} |
| `xvfbPssKb` | {'int': 7887} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1760} |
| `kind` | {'str': 1760} |
| `source` | {'str': 1760} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7887 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
