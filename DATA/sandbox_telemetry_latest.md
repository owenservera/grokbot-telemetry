# sandbox_telemetry_parse — 2026-12-22 19:31:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7839426 lines=17006
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7648 |
| `process_role_sample` | 7648 |
| `store_fuse_start` | 1698 |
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
| `chromeBrowserPssKb` | {'int': 7648} |
| `chromeGpuPssKb` | {'int': 7648} |
| `chromeOtherPssKb` | {'int': 7648} |
| `chromeProcesses` | {'int': 7648} |
| `chromeProfiles` | {'int': 7648} |
| `chromeRendererMaxPssKb` | {'int': 7648} |
| `chromeRendererPssKb` | {'int': 7648} |
| `chromeRenderers` | {'int': 7648} |
| `chromeTabs` | {'int': 7648} |
| `chromeTabsProbedProfiles` | {'int': 7648} |
| `chromeUtilityPssKb` | {'int': 7648} |
| `desktopPssKb` | {'int': 7648} |
| `hostPssKb` | {'int': 7648} |
| `kind` | {'str': 7648} |
| `memAvailableKb` | {'int': 7648} |
| `memTotalKb` | {'int': 7648} |
| `otherPssKb` | {'int': 7648} |
| `processes` | {'int': 7648} |
| `pssFallbackProcesses` | {'int': 7648} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7648} |
| `boundedLogPssKb` | {'int': 7648} |
| `boxNodeOtherPssKb` | {'int': 7648} |
| `cookiePersistPssKb` | {'int': 7648} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7648} |
| `execDaemonWindowProcesses` | {'int': 7648} |
| `execDaemonWindowPssKb` | {'int': 7648} |
| `kind` | {'str': 7648} |
| `playwrightServerPssKb` | {'int': 7648} |
| `playwrightWorkerPssKb` | {'int': 7648} |
| `sandHostPssKb` | {'int': 7648} |
| `sessionSyncPssKb` | {'int': 7648} |
| `supervisorPssKb` | {'int': 7648} |
| `uaGovernorPssKb` | {'int': 7648} |
| `unrecognizedNodeProcesses` | {'int': 7648} |
| `unrecognizedNodePssKb` | {'int': 7648} |
| `webBotAuthPssKb` | {'int': 7648} |
| `windowRouterPssKb` | {'int': 7648} |
| `xfcePanelPssKb` | {'int': 7648} |
| `xvfbPssKb` | {'int': 7648} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1698} |
| `kind` | {'str': 1698} |
| `source` | {'str': 1698} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7648 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
