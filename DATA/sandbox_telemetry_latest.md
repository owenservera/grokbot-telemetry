# sandbox_telemetry_parse — 2026-12-22 16:24:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7712799 lines=16730
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7525 |
| `process_role_sample` | 7525 |
| `store_fuse_start` | 1668 |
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
| `chromeBrowserPssKb` | {'int': 7525} |
| `chromeGpuPssKb` | {'int': 7525} |
| `chromeOtherPssKb` | {'int': 7525} |
| `chromeProcesses` | {'int': 7525} |
| `chromeProfiles` | {'int': 7525} |
| `chromeRendererMaxPssKb` | {'int': 7525} |
| `chromeRendererPssKb` | {'int': 7525} |
| `chromeRenderers` | {'int': 7525} |
| `chromeTabs` | {'int': 7525} |
| `chromeTabsProbedProfiles` | {'int': 7525} |
| `chromeUtilityPssKb` | {'int': 7525} |
| `desktopPssKb` | {'int': 7525} |
| `hostPssKb` | {'int': 7525} |
| `kind` | {'str': 7525} |
| `memAvailableKb` | {'int': 7525} |
| `memTotalKb` | {'int': 7525} |
| `otherPssKb` | {'int': 7525} |
| `processes` | {'int': 7525} |
| `pssFallbackProcesses` | {'int': 7525} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7525} |
| `boundedLogPssKb` | {'int': 7525} |
| `boxNodeOtherPssKb` | {'int': 7525} |
| `cookiePersistPssKb` | {'int': 7525} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7525} |
| `execDaemonWindowProcesses` | {'int': 7525} |
| `execDaemonWindowPssKb` | {'int': 7525} |
| `kind` | {'str': 7525} |
| `playwrightServerPssKb` | {'int': 7525} |
| `playwrightWorkerPssKb` | {'int': 7525} |
| `sandHostPssKb` | {'int': 7525} |
| `sessionSyncPssKb` | {'int': 7525} |
| `supervisorPssKb` | {'int': 7525} |
| `uaGovernorPssKb` | {'int': 7525} |
| `unrecognizedNodeProcesses` | {'int': 7525} |
| `unrecognizedNodePssKb` | {'int': 7525} |
| `webBotAuthPssKb` | {'int': 7525} |
| `windowRouterPssKb` | {'int': 7525} |
| `xfcePanelPssKb` | {'int': 7525} |
| `xvfbPssKb` | {'int': 7525} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1668} |
| `kind` | {'str': 1668} |
| `source` | {'str': 1668} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7525 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
