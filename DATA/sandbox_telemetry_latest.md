# sandbox_telemetry_parse — 2026-12-23 00:19:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8026214 lines=17418
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7829 |
| `process_role_sample` | 7829 |
| `store_fuse_start` | 1748 |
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
| `chromeBrowserPssKb` | {'int': 7829} |
| `chromeGpuPssKb` | {'int': 7829} |
| `chromeOtherPssKb` | {'int': 7829} |
| `chromeProcesses` | {'int': 7829} |
| `chromeProfiles` | {'int': 7829} |
| `chromeRendererMaxPssKb` | {'int': 7829} |
| `chromeRendererPssKb` | {'int': 7829} |
| `chromeRenderers` | {'int': 7829} |
| `chromeTabs` | {'int': 7829} |
| `chromeTabsProbedProfiles` | {'int': 7829} |
| `chromeUtilityPssKb` | {'int': 7829} |
| `desktopPssKb` | {'int': 7829} |
| `hostPssKb` | {'int': 7829} |
| `kind` | {'str': 7829} |
| `memAvailableKb` | {'int': 7829} |
| `memTotalKb` | {'int': 7829} |
| `otherPssKb` | {'int': 7829} |
| `processes` | {'int': 7829} |
| `pssFallbackProcesses` | {'int': 7829} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7829} |
| `boundedLogPssKb` | {'int': 7829} |
| `boxNodeOtherPssKb` | {'int': 7829} |
| `cookiePersistPssKb` | {'int': 7829} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7829} |
| `execDaemonWindowProcesses` | {'int': 7829} |
| `execDaemonWindowPssKb` | {'int': 7829} |
| `kind` | {'str': 7829} |
| `playwrightServerPssKb` | {'int': 7829} |
| `playwrightWorkerPssKb` | {'int': 7829} |
| `sandHostPssKb` | {'int': 7829} |
| `sessionSyncPssKb` | {'int': 7829} |
| `supervisorPssKb` | {'int': 7829} |
| `uaGovernorPssKb` | {'int': 7829} |
| `unrecognizedNodeProcesses` | {'int': 7829} |
| `unrecognizedNodePssKb` | {'int': 7829} |
| `webBotAuthPssKb` | {'int': 7829} |
| `windowRouterPssKb` | {'int': 7829} |
| `xfcePanelPssKb` | {'int': 7829} |
| `xvfbPssKb` | {'int': 7829} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1748} |
| `kind` | {'str': 1748} |
| `source` | {'str': 1748} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7829 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
