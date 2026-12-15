# sandbox_telemetry_parse — 2026-12-15 23:48:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3087605 lines=6759
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3011 |
| `process_role_sample` | 3011 |
| `store_fuse_start` | 727 |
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
| `chromeBrowserPssKb` | {'int': 3011} |
| `chromeGpuPssKb` | {'int': 3011} |
| `chromeOtherPssKb` | {'int': 3011} |
| `chromeProcesses` | {'int': 3011} |
| `chromeProfiles` | {'int': 3011} |
| `chromeRendererMaxPssKb` | {'int': 3011} |
| `chromeRendererPssKb` | {'int': 3011} |
| `chromeRenderers` | {'int': 3011} |
| `chromeTabs` | {'int': 3011} |
| `chromeTabsProbedProfiles` | {'int': 3011} |
| `chromeUtilityPssKb` | {'int': 3011} |
| `desktopPssKb` | {'int': 3011} |
| `hostPssKb` | {'int': 3011} |
| `kind` | {'str': 3011} |
| `memAvailableKb` | {'int': 3011} |
| `memTotalKb` | {'int': 3011} |
| `otherPssKb` | {'int': 3011} |
| `processes` | {'int': 3011} |
| `pssFallbackProcesses` | {'int': 3011} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3011} |
| `boundedLogPssKb` | {'int': 3011} |
| `boxNodeOtherPssKb` | {'int': 3011} |
| `cookiePersistPssKb` | {'int': 3011} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3011} |
| `execDaemonWindowProcesses` | {'int': 3011} |
| `execDaemonWindowPssKb` | {'int': 3011} |
| `kind` | {'str': 3011} |
| `playwrightServerPssKb` | {'int': 3011} |
| `playwrightWorkerPssKb` | {'int': 3011} |
| `sandHostPssKb` | {'int': 3011} |
| `sessionSyncPssKb` | {'int': 3011} |
| `supervisorPssKb` | {'int': 3011} |
| `uaGovernorPssKb` | {'int': 3011} |
| `unrecognizedNodeProcesses` | {'int': 3011} |
| `unrecognizedNodePssKb` | {'int': 3011} |
| `webBotAuthPssKb` | {'int': 3011} |
| `windowRouterPssKb` | {'int': 3011} |
| `xfcePanelPssKb` | {'int': 3011} |
| `xvfbPssKb` | {'int': 3011} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 727} |
| `kind` | {'str': 727} |
| `source` | {'str': 727} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3011 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
