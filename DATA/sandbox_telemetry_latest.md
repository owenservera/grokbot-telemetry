# sandbox_telemetry_parse — 2026-12-18 04:49:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5468222 lines=11861
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5332 |
| `process_role_sample` | 5332 |
| `store_fuse_start` | 1187 |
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
| `chromeBrowserPssKb` | {'int': 5332} |
| `chromeGpuPssKb` | {'int': 5332} |
| `chromeOtherPssKb` | {'int': 5332} |
| `chromeProcesses` | {'int': 5332} |
| `chromeProfiles` | {'int': 5332} |
| `chromeRendererMaxPssKb` | {'int': 5332} |
| `chromeRendererPssKb` | {'int': 5332} |
| `chromeRenderers` | {'int': 5332} |
| `chromeTabs` | {'int': 5332} |
| `chromeTabsProbedProfiles` | {'int': 5332} |
| `chromeUtilityPssKb` | {'int': 5332} |
| `desktopPssKb` | {'int': 5332} |
| `hostPssKb` | {'int': 5332} |
| `kind` | {'str': 5332} |
| `memAvailableKb` | {'int': 5332} |
| `memTotalKb` | {'int': 5332} |
| `otherPssKb` | {'int': 5332} |
| `processes` | {'int': 5332} |
| `pssFallbackProcesses` | {'int': 5332} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5332} |
| `boundedLogPssKb` | {'int': 5332} |
| `boxNodeOtherPssKb` | {'int': 5332} |
| `cookiePersistPssKb` | {'int': 5332} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5332} |
| `execDaemonWindowProcesses` | {'int': 5332} |
| `execDaemonWindowPssKb` | {'int': 5332} |
| `kind` | {'str': 5332} |
| `playwrightServerPssKb` | {'int': 5332} |
| `playwrightWorkerPssKb` | {'int': 5332} |
| `sandHostPssKb` | {'int': 5332} |
| `sessionSyncPssKb` | {'int': 5332} |
| `supervisorPssKb` | {'int': 5332} |
| `uaGovernorPssKb` | {'int': 5332} |
| `unrecognizedNodeProcesses` | {'int': 5332} |
| `unrecognizedNodePssKb` | {'int': 5332} |
| `webBotAuthPssKb` | {'int': 5332} |
| `windowRouterPssKb` | {'int': 5332} |
| `xfcePanelPssKb` | {'int': 5332} |
| `xvfbPssKb` | {'int': 5332} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1187} |
| `kind` | {'str': 1187} |
| `source` | {'str': 1187} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5332 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
