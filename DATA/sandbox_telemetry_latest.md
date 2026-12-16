# sandbox_telemetry_parse — 2026-12-16 21:26:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4034771 lines=8788
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3934 |
| `process_role_sample` | 3934 |
| `store_fuse_start` | 910 |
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
| `chromeBrowserPssKb` | {'int': 3934} |
| `chromeGpuPssKb` | {'int': 3934} |
| `chromeOtherPssKb` | {'int': 3934} |
| `chromeProcesses` | {'int': 3934} |
| `chromeProfiles` | {'int': 3934} |
| `chromeRendererMaxPssKb` | {'int': 3934} |
| `chromeRendererPssKb` | {'int': 3934} |
| `chromeRenderers` | {'int': 3934} |
| `chromeTabs` | {'int': 3934} |
| `chromeTabsProbedProfiles` | {'int': 3934} |
| `chromeUtilityPssKb` | {'int': 3934} |
| `desktopPssKb` | {'int': 3934} |
| `hostPssKb` | {'int': 3934} |
| `kind` | {'str': 3934} |
| `memAvailableKb` | {'int': 3934} |
| `memTotalKb` | {'int': 3934} |
| `otherPssKb` | {'int': 3934} |
| `processes` | {'int': 3934} |
| `pssFallbackProcesses` | {'int': 3934} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3934} |
| `boundedLogPssKb` | {'int': 3934} |
| `boxNodeOtherPssKb` | {'int': 3934} |
| `cookiePersistPssKb` | {'int': 3934} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3934} |
| `execDaemonWindowProcesses` | {'int': 3934} |
| `execDaemonWindowPssKb` | {'int': 3934} |
| `kind` | {'str': 3934} |
| `playwrightServerPssKb` | {'int': 3934} |
| `playwrightWorkerPssKb` | {'int': 3934} |
| `sandHostPssKb` | {'int': 3934} |
| `sessionSyncPssKb` | {'int': 3934} |
| `supervisorPssKb` | {'int': 3934} |
| `uaGovernorPssKb` | {'int': 3934} |
| `unrecognizedNodeProcesses` | {'int': 3934} |
| `unrecognizedNodePssKb` | {'int': 3934} |
| `webBotAuthPssKb` | {'int': 3934} |
| `windowRouterPssKb` | {'int': 3934} |
| `xfcePanelPssKb` | {'int': 3934} |
| `xvfbPssKb` | {'int': 3934} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 910} |
| `kind` | {'str': 910} |
| `source` | {'str': 910} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3934 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
