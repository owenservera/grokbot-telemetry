# sandbox_telemetry_parse — 2026-12-16 00:32:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3119475 lines=6828
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3042 |
| `process_role_sample` | 3042 |
| `store_fuse_start` | 734 |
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
| `chromeBrowserPssKb` | {'int': 3042} |
| `chromeGpuPssKb` | {'int': 3042} |
| `chromeOtherPssKb` | {'int': 3042} |
| `chromeProcesses` | {'int': 3042} |
| `chromeProfiles` | {'int': 3042} |
| `chromeRendererMaxPssKb` | {'int': 3042} |
| `chromeRendererPssKb` | {'int': 3042} |
| `chromeRenderers` | {'int': 3042} |
| `chromeTabs` | {'int': 3042} |
| `chromeTabsProbedProfiles` | {'int': 3042} |
| `chromeUtilityPssKb` | {'int': 3042} |
| `desktopPssKb` | {'int': 3042} |
| `hostPssKb` | {'int': 3042} |
| `kind` | {'str': 3042} |
| `memAvailableKb` | {'int': 3042} |
| `memTotalKb` | {'int': 3042} |
| `otherPssKb` | {'int': 3042} |
| `processes` | {'int': 3042} |
| `pssFallbackProcesses` | {'int': 3042} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3042} |
| `boundedLogPssKb` | {'int': 3042} |
| `boxNodeOtherPssKb` | {'int': 3042} |
| `cookiePersistPssKb` | {'int': 3042} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3042} |
| `execDaemonWindowProcesses` | {'int': 3042} |
| `execDaemonWindowPssKb` | {'int': 3042} |
| `kind` | {'str': 3042} |
| `playwrightServerPssKb` | {'int': 3042} |
| `playwrightWorkerPssKb` | {'int': 3042} |
| `sandHostPssKb` | {'int': 3042} |
| `sessionSyncPssKb` | {'int': 3042} |
| `supervisorPssKb` | {'int': 3042} |
| `uaGovernorPssKb` | {'int': 3042} |
| `unrecognizedNodeProcesses` | {'int': 3042} |
| `unrecognizedNodePssKb` | {'int': 3042} |
| `webBotAuthPssKb` | {'int': 3042} |
| `windowRouterPssKb` | {'int': 3042} |
| `xfcePanelPssKb` | {'int': 3042} |
| `xvfbPssKb` | {'int': 3042} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 734} |
| `kind` | {'str': 734} |
| `source` | {'str': 734} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3042 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
