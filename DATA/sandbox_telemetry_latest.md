# sandbox_telemetry_parse — 2026-12-21 19:22:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6836587 lines=14829
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6670 |
| `process_role_sample` | 6670 |
| `store_fuse_start` | 1477 |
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
| `chromeBrowserPssKb` | {'int': 6670} |
| `chromeGpuPssKb` | {'int': 6670} |
| `chromeOtherPssKb` | {'int': 6670} |
| `chromeProcesses` | {'int': 6670} |
| `chromeProfiles` | {'int': 6670} |
| `chromeRendererMaxPssKb` | {'int': 6670} |
| `chromeRendererPssKb` | {'int': 6670} |
| `chromeRenderers` | {'int': 6670} |
| `chromeTabs` | {'int': 6670} |
| `chromeTabsProbedProfiles` | {'int': 6670} |
| `chromeUtilityPssKb` | {'int': 6670} |
| `desktopPssKb` | {'int': 6670} |
| `hostPssKb` | {'int': 6670} |
| `kind` | {'str': 6670} |
| `memAvailableKb` | {'int': 6670} |
| `memTotalKb` | {'int': 6670} |
| `otherPssKb` | {'int': 6670} |
| `processes` | {'int': 6670} |
| `pssFallbackProcesses` | {'int': 6670} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6670} |
| `boundedLogPssKb` | {'int': 6670} |
| `boxNodeOtherPssKb` | {'int': 6670} |
| `cookiePersistPssKb` | {'int': 6670} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6670} |
| `execDaemonWindowProcesses` | {'int': 6670} |
| `execDaemonWindowPssKb` | {'int': 6670} |
| `kind` | {'str': 6670} |
| `playwrightServerPssKb` | {'int': 6670} |
| `playwrightWorkerPssKb` | {'int': 6670} |
| `sandHostPssKb` | {'int': 6670} |
| `sessionSyncPssKb` | {'int': 6670} |
| `supervisorPssKb` | {'int': 6670} |
| `uaGovernorPssKb` | {'int': 6670} |
| `unrecognizedNodeProcesses` | {'int': 6670} |
| `unrecognizedNodePssKb` | {'int': 6670} |
| `webBotAuthPssKb` | {'int': 6670} |
| `windowRouterPssKb` | {'int': 6670} |
| `xfcePanelPssKb` | {'int': 6670} |
| `xvfbPssKb` | {'int': 6670} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1477} |
| `kind` | {'str': 1477} |
| `source` | {'str': 1477} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6670 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
