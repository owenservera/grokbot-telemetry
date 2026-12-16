# sandbox_telemetry_parse — 2026-12-16 15:47:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3775695 lines=8239
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3681 |
| `process_role_sample` | 3681 |
| `store_fuse_start` | 867 |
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
| `chromeBrowserPssKb` | {'int': 3681} |
| `chromeGpuPssKb` | {'int': 3681} |
| `chromeOtherPssKb` | {'int': 3681} |
| `chromeProcesses` | {'int': 3681} |
| `chromeProfiles` | {'int': 3681} |
| `chromeRendererMaxPssKb` | {'int': 3681} |
| `chromeRendererPssKb` | {'int': 3681} |
| `chromeRenderers` | {'int': 3681} |
| `chromeTabs` | {'int': 3681} |
| `chromeTabsProbedProfiles` | {'int': 3681} |
| `chromeUtilityPssKb` | {'int': 3681} |
| `desktopPssKb` | {'int': 3681} |
| `hostPssKb` | {'int': 3681} |
| `kind` | {'str': 3681} |
| `memAvailableKb` | {'int': 3681} |
| `memTotalKb` | {'int': 3681} |
| `otherPssKb` | {'int': 3681} |
| `processes` | {'int': 3681} |
| `pssFallbackProcesses` | {'int': 3681} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3681} |
| `boundedLogPssKb` | {'int': 3681} |
| `boxNodeOtherPssKb` | {'int': 3681} |
| `cookiePersistPssKb` | {'int': 3681} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3681} |
| `execDaemonWindowProcesses` | {'int': 3681} |
| `execDaemonWindowPssKb` | {'int': 3681} |
| `kind` | {'str': 3681} |
| `playwrightServerPssKb` | {'int': 3681} |
| `playwrightWorkerPssKb` | {'int': 3681} |
| `sandHostPssKb` | {'int': 3681} |
| `sessionSyncPssKb` | {'int': 3681} |
| `supervisorPssKb` | {'int': 3681} |
| `uaGovernorPssKb` | {'int': 3681} |
| `unrecognizedNodeProcesses` | {'int': 3681} |
| `unrecognizedNodePssKb` | {'int': 3681} |
| `webBotAuthPssKb` | {'int': 3681} |
| `windowRouterPssKb` | {'int': 3681} |
| `xfcePanelPssKb` | {'int': 3681} |
| `xvfbPssKb` | {'int': 3681} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 867} |
| `kind` | {'str': 867} |
| `source` | {'str': 867} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3681 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
