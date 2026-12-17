# sandbox_telemetry_parse — 2026-12-18 00:05:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5257959 lines=11412
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5126 |
| `process_role_sample` | 5126 |
| `store_fuse_start` | 1150 |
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
| `chromeBrowserPssKb` | {'int': 5126} |
| `chromeGpuPssKb` | {'int': 5126} |
| `chromeOtherPssKb` | {'int': 5126} |
| `chromeProcesses` | {'int': 5126} |
| `chromeProfiles` | {'int': 5126} |
| `chromeRendererMaxPssKb` | {'int': 5126} |
| `chromeRendererPssKb` | {'int': 5126} |
| `chromeRenderers` | {'int': 5126} |
| `chromeTabs` | {'int': 5126} |
| `chromeTabsProbedProfiles` | {'int': 5126} |
| `chromeUtilityPssKb` | {'int': 5126} |
| `desktopPssKb` | {'int': 5126} |
| `hostPssKb` | {'int': 5126} |
| `kind` | {'str': 5126} |
| `memAvailableKb` | {'int': 5126} |
| `memTotalKb` | {'int': 5126} |
| `otherPssKb` | {'int': 5126} |
| `processes` | {'int': 5126} |
| `pssFallbackProcesses` | {'int': 5126} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5126} |
| `boundedLogPssKb` | {'int': 5126} |
| `boxNodeOtherPssKb` | {'int': 5126} |
| `cookiePersistPssKb` | {'int': 5126} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5126} |
| `execDaemonWindowProcesses` | {'int': 5126} |
| `execDaemonWindowPssKb` | {'int': 5126} |
| `kind` | {'str': 5126} |
| `playwrightServerPssKb` | {'int': 5126} |
| `playwrightWorkerPssKb` | {'int': 5126} |
| `sandHostPssKb` | {'int': 5126} |
| `sessionSyncPssKb` | {'int': 5126} |
| `supervisorPssKb` | {'int': 5126} |
| `uaGovernorPssKb` | {'int': 5126} |
| `unrecognizedNodeProcesses` | {'int': 5126} |
| `unrecognizedNodePssKb` | {'int': 5126} |
| `webBotAuthPssKb` | {'int': 5126} |
| `windowRouterPssKb` | {'int': 5126} |
| `xfcePanelPssKb` | {'int': 5126} |
| `xvfbPssKb` | {'int': 5126} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1150} |
| `kind` | {'str': 1150} |
| `source` | {'str': 1150} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5126 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
