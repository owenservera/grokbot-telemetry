# sandbox_telemetry_parse — 2026-12-18 16:36:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5960189 lines=12931
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5813 |
| `process_role_sample` | 5813 |
| `store_fuse_start` | 1295 |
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
| `chromeBrowserPssKb` | {'int': 5813} |
| `chromeGpuPssKb` | {'int': 5813} |
| `chromeOtherPssKb` | {'int': 5813} |
| `chromeProcesses` | {'int': 5813} |
| `chromeProfiles` | {'int': 5813} |
| `chromeRendererMaxPssKb` | {'int': 5813} |
| `chromeRendererPssKb` | {'int': 5813} |
| `chromeRenderers` | {'int': 5813} |
| `chromeTabs` | {'int': 5813} |
| `chromeTabsProbedProfiles` | {'int': 5813} |
| `chromeUtilityPssKb` | {'int': 5813} |
| `desktopPssKb` | {'int': 5813} |
| `hostPssKb` | {'int': 5813} |
| `kind` | {'str': 5813} |
| `memAvailableKb` | {'int': 5813} |
| `memTotalKb` | {'int': 5813} |
| `otherPssKb` | {'int': 5813} |
| `processes` | {'int': 5813} |
| `pssFallbackProcesses` | {'int': 5813} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5813} |
| `boundedLogPssKb` | {'int': 5813} |
| `boxNodeOtherPssKb` | {'int': 5813} |
| `cookiePersistPssKb` | {'int': 5813} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5813} |
| `execDaemonWindowProcesses` | {'int': 5813} |
| `execDaemonWindowPssKb` | {'int': 5813} |
| `kind` | {'str': 5813} |
| `playwrightServerPssKb` | {'int': 5813} |
| `playwrightWorkerPssKb` | {'int': 5813} |
| `sandHostPssKb` | {'int': 5813} |
| `sessionSyncPssKb` | {'int': 5813} |
| `supervisorPssKb` | {'int': 5813} |
| `uaGovernorPssKb` | {'int': 5813} |
| `unrecognizedNodeProcesses` | {'int': 5813} |
| `unrecognizedNodePssKb` | {'int': 5813} |
| `webBotAuthPssKb` | {'int': 5813} |
| `windowRouterPssKb` | {'int': 5813} |
| `xfcePanelPssKb` | {'int': 5813} |
| `xvfbPssKb` | {'int': 5813} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1295} |
| `kind` | {'str': 1295} |
| `source` | {'str': 1295} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5813 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
