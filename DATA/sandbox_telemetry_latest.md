# sandbox_telemetry_parse — 2026-12-18 02:33:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5362267 lines=11635
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5228 |
| `process_role_sample` | 5228 |
| `store_fuse_start` | 1169 |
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
| `chromeBrowserPssKb` | {'int': 5228} |
| `chromeGpuPssKb` | {'int': 5228} |
| `chromeOtherPssKb` | {'int': 5228} |
| `chromeProcesses` | {'int': 5228} |
| `chromeProfiles` | {'int': 5228} |
| `chromeRendererMaxPssKb` | {'int': 5228} |
| `chromeRendererPssKb` | {'int': 5228} |
| `chromeRenderers` | {'int': 5228} |
| `chromeTabs` | {'int': 5228} |
| `chromeTabsProbedProfiles` | {'int': 5228} |
| `chromeUtilityPssKb` | {'int': 5228} |
| `desktopPssKb` | {'int': 5228} |
| `hostPssKb` | {'int': 5228} |
| `kind` | {'str': 5228} |
| `memAvailableKb` | {'int': 5228} |
| `memTotalKb` | {'int': 5228} |
| `otherPssKb` | {'int': 5228} |
| `processes` | {'int': 5228} |
| `pssFallbackProcesses` | {'int': 5228} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5228} |
| `boundedLogPssKb` | {'int': 5228} |
| `boxNodeOtherPssKb` | {'int': 5228} |
| `cookiePersistPssKb` | {'int': 5228} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5228} |
| `execDaemonWindowProcesses` | {'int': 5228} |
| `execDaemonWindowPssKb` | {'int': 5228} |
| `kind` | {'str': 5228} |
| `playwrightServerPssKb` | {'int': 5228} |
| `playwrightWorkerPssKb` | {'int': 5228} |
| `sandHostPssKb` | {'int': 5228} |
| `sessionSyncPssKb` | {'int': 5228} |
| `supervisorPssKb` | {'int': 5228} |
| `uaGovernorPssKb` | {'int': 5228} |
| `unrecognizedNodeProcesses` | {'int': 5228} |
| `unrecognizedNodePssKb` | {'int': 5228} |
| `webBotAuthPssKb` | {'int': 5228} |
| `windowRouterPssKb` | {'int': 5228} |
| `xfcePanelPssKb` | {'int': 5228} |
| `xvfbPssKb` | {'int': 5228} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1169} |
| `kind` | {'str': 1169} |
| `source` | {'str': 1169} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5228 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
