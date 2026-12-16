# sandbox_telemetry_parse — 2026-12-16 01:08:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3144194 lines=6882
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3066 |
| `process_role_sample` | 3066 |
| `store_fuse_start` | 740 |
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
| `chromeBrowserPssKb` | {'int': 3066} |
| `chromeGpuPssKb` | {'int': 3066} |
| `chromeOtherPssKb` | {'int': 3066} |
| `chromeProcesses` | {'int': 3066} |
| `chromeProfiles` | {'int': 3066} |
| `chromeRendererMaxPssKb` | {'int': 3066} |
| `chromeRendererPssKb` | {'int': 3066} |
| `chromeRenderers` | {'int': 3066} |
| `chromeTabs` | {'int': 3066} |
| `chromeTabsProbedProfiles` | {'int': 3066} |
| `chromeUtilityPssKb` | {'int': 3066} |
| `desktopPssKb` | {'int': 3066} |
| `hostPssKb` | {'int': 3066} |
| `kind` | {'str': 3066} |
| `memAvailableKb` | {'int': 3066} |
| `memTotalKb` | {'int': 3066} |
| `otherPssKb` | {'int': 3066} |
| `processes` | {'int': 3066} |
| `pssFallbackProcesses` | {'int': 3066} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3066} |
| `boundedLogPssKb` | {'int': 3066} |
| `boxNodeOtherPssKb` | {'int': 3066} |
| `cookiePersistPssKb` | {'int': 3066} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3066} |
| `execDaemonWindowProcesses` | {'int': 3066} |
| `execDaemonWindowPssKb` | {'int': 3066} |
| `kind` | {'str': 3066} |
| `playwrightServerPssKb` | {'int': 3066} |
| `playwrightWorkerPssKb` | {'int': 3066} |
| `sandHostPssKb` | {'int': 3066} |
| `sessionSyncPssKb` | {'int': 3066} |
| `supervisorPssKb` | {'int': 3066} |
| `uaGovernorPssKb` | {'int': 3066} |
| `unrecognizedNodeProcesses` | {'int': 3066} |
| `unrecognizedNodePssKb` | {'int': 3066} |
| `webBotAuthPssKb` | {'int': 3066} |
| `windowRouterPssKb` | {'int': 3066} |
| `xfcePanelPssKb` | {'int': 3066} |
| `xvfbPssKb` | {'int': 3066} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 740} |
| `kind` | {'str': 740} |
| `source` | {'str': 740} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3066 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
