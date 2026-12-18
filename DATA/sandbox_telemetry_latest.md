# sandbox_telemetry_parse — 2026-12-18 21:08:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6140685 lines=13328
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5989 |
| `process_role_sample` | 5989 |
| `store_fuse_start` | 1340 |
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
| `chromeBrowserPssKb` | {'int': 5989} |
| `chromeGpuPssKb` | {'int': 5989} |
| `chromeOtherPssKb` | {'int': 5989} |
| `chromeProcesses` | {'int': 5989} |
| `chromeProfiles` | {'int': 5989} |
| `chromeRendererMaxPssKb` | {'int': 5989} |
| `chromeRendererPssKb` | {'int': 5989} |
| `chromeRenderers` | {'int': 5989} |
| `chromeTabs` | {'int': 5989} |
| `chromeTabsProbedProfiles` | {'int': 5989} |
| `chromeUtilityPssKb` | {'int': 5989} |
| `desktopPssKb` | {'int': 5989} |
| `hostPssKb` | {'int': 5989} |
| `kind` | {'str': 5989} |
| `memAvailableKb` | {'int': 5989} |
| `memTotalKb` | {'int': 5989} |
| `otherPssKb` | {'int': 5989} |
| `processes` | {'int': 5989} |
| `pssFallbackProcesses` | {'int': 5989} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5989} |
| `boundedLogPssKb` | {'int': 5989} |
| `boxNodeOtherPssKb` | {'int': 5989} |
| `cookiePersistPssKb` | {'int': 5989} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5989} |
| `execDaemonWindowProcesses` | {'int': 5989} |
| `execDaemonWindowPssKb` | {'int': 5989} |
| `kind` | {'str': 5989} |
| `playwrightServerPssKb` | {'int': 5989} |
| `playwrightWorkerPssKb` | {'int': 5989} |
| `sandHostPssKb` | {'int': 5989} |
| `sessionSyncPssKb` | {'int': 5989} |
| `supervisorPssKb` | {'int': 5989} |
| `uaGovernorPssKb` | {'int': 5989} |
| `unrecognizedNodeProcesses` | {'int': 5989} |
| `unrecognizedNodePssKb` | {'int': 5989} |
| `webBotAuthPssKb` | {'int': 5989} |
| `windowRouterPssKb` | {'int': 5989} |
| `xfcePanelPssKb` | {'int': 5989} |
| `xvfbPssKb` | {'int': 5989} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1340} |
| `kind` | {'str': 1340} |
| `source` | {'str': 1340} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5989 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
