# sandbox_telemetry_parse — 2026-12-18 17:24:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5991103 lines=13001
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5843 |
| `process_role_sample` | 5843 |
| `store_fuse_start` | 1305 |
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
| `chromeBrowserPssKb` | {'int': 5843} |
| `chromeGpuPssKb` | {'int': 5843} |
| `chromeOtherPssKb` | {'int': 5843} |
| `chromeProcesses` | {'int': 5843} |
| `chromeProfiles` | {'int': 5843} |
| `chromeRendererMaxPssKb` | {'int': 5843} |
| `chromeRendererPssKb` | {'int': 5843} |
| `chromeRenderers` | {'int': 5843} |
| `chromeTabs` | {'int': 5843} |
| `chromeTabsProbedProfiles` | {'int': 5843} |
| `chromeUtilityPssKb` | {'int': 5843} |
| `desktopPssKb` | {'int': 5843} |
| `hostPssKb` | {'int': 5843} |
| `kind` | {'str': 5843} |
| `memAvailableKb` | {'int': 5843} |
| `memTotalKb` | {'int': 5843} |
| `otherPssKb` | {'int': 5843} |
| `processes` | {'int': 5843} |
| `pssFallbackProcesses` | {'int': 5843} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5843} |
| `boundedLogPssKb` | {'int': 5843} |
| `boxNodeOtherPssKb` | {'int': 5843} |
| `cookiePersistPssKb` | {'int': 5843} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5843} |
| `execDaemonWindowProcesses` | {'int': 5843} |
| `execDaemonWindowPssKb` | {'int': 5843} |
| `kind` | {'str': 5843} |
| `playwrightServerPssKb` | {'int': 5843} |
| `playwrightWorkerPssKb` | {'int': 5843} |
| `sandHostPssKb` | {'int': 5843} |
| `sessionSyncPssKb` | {'int': 5843} |
| `supervisorPssKb` | {'int': 5843} |
| `uaGovernorPssKb` | {'int': 5843} |
| `unrecognizedNodeProcesses` | {'int': 5843} |
| `unrecognizedNodePssKb` | {'int': 5843} |
| `webBotAuthPssKb` | {'int': 5843} |
| `windowRouterPssKb` | {'int': 5843} |
| `xfcePanelPssKb` | {'int': 5843} |
| `xvfbPssKb` | {'int': 5843} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1305} |
| `kind` | {'str': 1305} |
| `source` | {'str': 1305} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5843 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
