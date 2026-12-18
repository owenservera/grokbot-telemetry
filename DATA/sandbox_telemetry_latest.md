# sandbox_telemetry_parse — 2026-12-18 09:09:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5655337 lines=12268
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5515 |
| `process_role_sample` | 5515 |
| `store_fuse_start` | 1228 |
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
| `chromeBrowserPssKb` | {'int': 5515} |
| `chromeGpuPssKb` | {'int': 5515} |
| `chromeOtherPssKb` | {'int': 5515} |
| `chromeProcesses` | {'int': 5515} |
| `chromeProfiles` | {'int': 5515} |
| `chromeRendererMaxPssKb` | {'int': 5515} |
| `chromeRendererPssKb` | {'int': 5515} |
| `chromeRenderers` | {'int': 5515} |
| `chromeTabs` | {'int': 5515} |
| `chromeTabsProbedProfiles` | {'int': 5515} |
| `chromeUtilityPssKb` | {'int': 5515} |
| `desktopPssKb` | {'int': 5515} |
| `hostPssKb` | {'int': 5515} |
| `kind` | {'str': 5515} |
| `memAvailableKb` | {'int': 5515} |
| `memTotalKb` | {'int': 5515} |
| `otherPssKb` | {'int': 5515} |
| `processes` | {'int': 5515} |
| `pssFallbackProcesses` | {'int': 5515} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5515} |
| `boundedLogPssKb` | {'int': 5515} |
| `boxNodeOtherPssKb` | {'int': 5515} |
| `cookiePersistPssKb` | {'int': 5515} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5515} |
| `execDaemonWindowProcesses` | {'int': 5515} |
| `execDaemonWindowPssKb` | {'int': 5515} |
| `kind` | {'str': 5515} |
| `playwrightServerPssKb` | {'int': 5515} |
| `playwrightWorkerPssKb` | {'int': 5515} |
| `sandHostPssKb` | {'int': 5515} |
| `sessionSyncPssKb` | {'int': 5515} |
| `supervisorPssKb` | {'int': 5515} |
| `uaGovernorPssKb` | {'int': 5515} |
| `unrecognizedNodeProcesses` | {'int': 5515} |
| `unrecognizedNodePssKb` | {'int': 5515} |
| `webBotAuthPssKb` | {'int': 5515} |
| `windowRouterPssKb` | {'int': 5515} |
| `xfcePanelPssKb` | {'int': 5515} |
| `xvfbPssKb` | {'int': 5515} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1228} |
| `kind` | {'str': 1228} |
| `source` | {'str': 1228} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5515 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
