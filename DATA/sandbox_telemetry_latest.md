# sandbox_telemetry_parse — 2026-12-18 21:29:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6161961 lines=13372
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6010 |
| `process_role_sample` | 6010 |
| `store_fuse_start` | 1342 |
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
| `chromeBrowserPssKb` | {'int': 6010} |
| `chromeGpuPssKb` | {'int': 6010} |
| `chromeOtherPssKb` | {'int': 6010} |
| `chromeProcesses` | {'int': 6010} |
| `chromeProfiles` | {'int': 6010} |
| `chromeRendererMaxPssKb` | {'int': 6010} |
| `chromeRendererPssKb` | {'int': 6010} |
| `chromeRenderers` | {'int': 6010} |
| `chromeTabs` | {'int': 6010} |
| `chromeTabsProbedProfiles` | {'int': 6010} |
| `chromeUtilityPssKb` | {'int': 6010} |
| `desktopPssKb` | {'int': 6010} |
| `hostPssKb` | {'int': 6010} |
| `kind` | {'str': 6010} |
| `memAvailableKb` | {'int': 6010} |
| `memTotalKb` | {'int': 6010} |
| `otherPssKb` | {'int': 6010} |
| `processes` | {'int': 6010} |
| `pssFallbackProcesses` | {'int': 6010} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6010} |
| `boundedLogPssKb` | {'int': 6010} |
| `boxNodeOtherPssKb` | {'int': 6010} |
| `cookiePersistPssKb` | {'int': 6010} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6010} |
| `execDaemonWindowProcesses` | {'int': 6010} |
| `execDaemonWindowPssKb` | {'int': 6010} |
| `kind` | {'str': 6010} |
| `playwrightServerPssKb` | {'int': 6010} |
| `playwrightWorkerPssKb` | {'int': 6010} |
| `sandHostPssKb` | {'int': 6010} |
| `sessionSyncPssKb` | {'int': 6010} |
| `supervisorPssKb` | {'int': 6010} |
| `uaGovernorPssKb` | {'int': 6010} |
| `unrecognizedNodeProcesses` | {'int': 6010} |
| `unrecognizedNodePssKb` | {'int': 6010} |
| `webBotAuthPssKb` | {'int': 6010} |
| `windowRouterPssKb` | {'int': 6010} |
| `xfcePanelPssKb` | {'int': 6010} |
| `xvfbPssKb` | {'int': 6010} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1342} |
| `kind` | {'str': 1342} |
| `source` | {'str': 1342} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6010 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
