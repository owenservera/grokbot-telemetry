# sandbox_telemetry_parse — 2026-12-17 13:03:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4766957 lines=10352
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4648 |
| `process_role_sample` | 4648 |
| `store_fuse_start` | 1046 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 4648} |
| `chromeGpuPssKb` | {'int': 4648} |
| `chromeOtherPssKb` | {'int': 4648} |
| `chromeProcesses` | {'int': 4648} |
| `chromeProfiles` | {'int': 4648} |
| `chromeRendererMaxPssKb` | {'int': 4648} |
| `chromeRendererPssKb` | {'int': 4648} |
| `chromeRenderers` | {'int': 4648} |
| `chromeTabs` | {'int': 4648} |
| `chromeTabsProbedProfiles` | {'int': 4648} |
| `chromeUtilityPssKb` | {'int': 4648} |
| `desktopPssKb` | {'int': 4648} |
| `hostPssKb` | {'int': 4648} |
| `kind` | {'str': 4648} |
| `memAvailableKb` | {'int': 4648} |
| `memTotalKb` | {'int': 4648} |
| `otherPssKb` | {'int': 4648} |
| `processes` | {'int': 4648} |
| `pssFallbackProcesses` | {'int': 4648} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4648} |
| `boundedLogPssKb` | {'int': 4648} |
| `boxNodeOtherPssKb` | {'int': 4648} |
| `cookiePersistPssKb` | {'int': 4648} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4648} |
| `execDaemonWindowProcesses` | {'int': 4648} |
| `execDaemonWindowPssKb` | {'int': 4648} |
| `kind` | {'str': 4648} |
| `playwrightServerPssKb` | {'int': 4648} |
| `playwrightWorkerPssKb` | {'int': 4648} |
| `sandHostPssKb` | {'int': 4648} |
| `sessionSyncPssKb` | {'int': 4648} |
| `supervisorPssKb` | {'int': 4648} |
| `uaGovernorPssKb` | {'int': 4648} |
| `unrecognizedNodeProcesses` | {'int': 4648} |
| `unrecognizedNodePssKb` | {'int': 4648} |
| `webBotAuthPssKb` | {'int': 4648} |
| `windowRouterPssKb` | {'int': 4648} |
| `xfcePanelPssKb` | {'int': 4648} |
| `xvfbPssKb` | {'int': 4648} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1046} |
| `kind` | {'str': 1046} |
| `source` | {'str': 1046} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4648 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
