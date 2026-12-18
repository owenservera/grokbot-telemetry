# sandbox_telemetry_parse — 2026-12-19 00:26:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6287831 lines=13647
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6133 |
| `process_role_sample` | 6133 |
| `store_fuse_start` | 1371 |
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
| `chromeBrowserPssKb` | {'int': 6133} |
| `chromeGpuPssKb` | {'int': 6133} |
| `chromeOtherPssKb` | {'int': 6133} |
| `chromeProcesses` | {'int': 6133} |
| `chromeProfiles` | {'int': 6133} |
| `chromeRendererMaxPssKb` | {'int': 6133} |
| `chromeRendererPssKb` | {'int': 6133} |
| `chromeRenderers` | {'int': 6133} |
| `chromeTabs` | {'int': 6133} |
| `chromeTabsProbedProfiles` | {'int': 6133} |
| `chromeUtilityPssKb` | {'int': 6133} |
| `desktopPssKb` | {'int': 6133} |
| `hostPssKb` | {'int': 6133} |
| `kind` | {'str': 6133} |
| `memAvailableKb` | {'int': 6133} |
| `memTotalKb` | {'int': 6133} |
| `otherPssKb` | {'int': 6133} |
| `processes` | {'int': 6133} |
| `pssFallbackProcesses` | {'int': 6133} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6133} |
| `boundedLogPssKb` | {'int': 6133} |
| `boxNodeOtherPssKb` | {'int': 6133} |
| `cookiePersistPssKb` | {'int': 6133} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6133} |
| `execDaemonWindowProcesses` | {'int': 6133} |
| `execDaemonWindowPssKb` | {'int': 6133} |
| `kind` | {'str': 6133} |
| `playwrightServerPssKb` | {'int': 6133} |
| `playwrightWorkerPssKb` | {'int': 6133} |
| `sandHostPssKb` | {'int': 6133} |
| `sessionSyncPssKb` | {'int': 6133} |
| `supervisorPssKb` | {'int': 6133} |
| `uaGovernorPssKb` | {'int': 6133} |
| `unrecognizedNodeProcesses` | {'int': 6133} |
| `unrecognizedNodePssKb` | {'int': 6133} |
| `webBotAuthPssKb` | {'int': 6133} |
| `windowRouterPssKb` | {'int': 6133} |
| `xfcePanelPssKb` | {'int': 6133} |
| `xvfbPssKb` | {'int': 6133} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1371} |
| `kind` | {'str': 1371} |
| `source` | {'str': 1371} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6133 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
