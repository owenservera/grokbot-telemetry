# sandbox_telemetry_parse — 2026-12-16 21:33:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4040919 lines=8801
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3940 |
| `process_role_sample` | 3940 |
| `store_fuse_start` | 911 |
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
| `chromeBrowserPssKb` | {'int': 3940} |
| `chromeGpuPssKb` | {'int': 3940} |
| `chromeOtherPssKb` | {'int': 3940} |
| `chromeProcesses` | {'int': 3940} |
| `chromeProfiles` | {'int': 3940} |
| `chromeRendererMaxPssKb` | {'int': 3940} |
| `chromeRendererPssKb` | {'int': 3940} |
| `chromeRenderers` | {'int': 3940} |
| `chromeTabs` | {'int': 3940} |
| `chromeTabsProbedProfiles` | {'int': 3940} |
| `chromeUtilityPssKb` | {'int': 3940} |
| `desktopPssKb` | {'int': 3940} |
| `hostPssKb` | {'int': 3940} |
| `kind` | {'str': 3940} |
| `memAvailableKb` | {'int': 3940} |
| `memTotalKb` | {'int': 3940} |
| `otherPssKb` | {'int': 3940} |
| `processes` | {'int': 3940} |
| `pssFallbackProcesses` | {'int': 3940} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3940} |
| `boundedLogPssKb` | {'int': 3940} |
| `boxNodeOtherPssKb` | {'int': 3940} |
| `cookiePersistPssKb` | {'int': 3940} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3940} |
| `execDaemonWindowProcesses` | {'int': 3940} |
| `execDaemonWindowPssKb` | {'int': 3940} |
| `kind` | {'str': 3940} |
| `playwrightServerPssKb` | {'int': 3940} |
| `playwrightWorkerPssKb` | {'int': 3940} |
| `sandHostPssKb` | {'int': 3940} |
| `sessionSyncPssKb` | {'int': 3940} |
| `supervisorPssKb` | {'int': 3940} |
| `uaGovernorPssKb` | {'int': 3940} |
| `unrecognizedNodeProcesses` | {'int': 3940} |
| `unrecognizedNodePssKb` | {'int': 3940} |
| `webBotAuthPssKb` | {'int': 3940} |
| `windowRouterPssKb` | {'int': 3940} |
| `xfcePanelPssKb` | {'int': 3940} |
| `xvfbPssKb` | {'int': 3940} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 911} |
| `kind` | {'str': 911} |
| `source` | {'str': 911} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3940 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
