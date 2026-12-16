# sandbox_telemetry_parse — 2026-12-16 18:37:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3905565 lines=8512
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3808 |
| `process_role_sample` | 3808 |
| `store_fuse_start` | 886 |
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
| `chromeBrowserPssKb` | {'int': 3808} |
| `chromeGpuPssKb` | {'int': 3808} |
| `chromeOtherPssKb` | {'int': 3808} |
| `chromeProcesses` | {'int': 3808} |
| `chromeProfiles` | {'int': 3808} |
| `chromeRendererMaxPssKb` | {'int': 3808} |
| `chromeRendererPssKb` | {'int': 3808} |
| `chromeRenderers` | {'int': 3808} |
| `chromeTabs` | {'int': 3808} |
| `chromeTabsProbedProfiles` | {'int': 3808} |
| `chromeUtilityPssKb` | {'int': 3808} |
| `desktopPssKb` | {'int': 3808} |
| `hostPssKb` | {'int': 3808} |
| `kind` | {'str': 3808} |
| `memAvailableKb` | {'int': 3808} |
| `memTotalKb` | {'int': 3808} |
| `otherPssKb` | {'int': 3808} |
| `processes` | {'int': 3808} |
| `pssFallbackProcesses` | {'int': 3808} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3808} |
| `boundedLogPssKb` | {'int': 3808} |
| `boxNodeOtherPssKb` | {'int': 3808} |
| `cookiePersistPssKb` | {'int': 3808} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3808} |
| `execDaemonWindowProcesses` | {'int': 3808} |
| `execDaemonWindowPssKb` | {'int': 3808} |
| `kind` | {'str': 3808} |
| `playwrightServerPssKb` | {'int': 3808} |
| `playwrightWorkerPssKb` | {'int': 3808} |
| `sandHostPssKb` | {'int': 3808} |
| `sessionSyncPssKb` | {'int': 3808} |
| `supervisorPssKb` | {'int': 3808} |
| `uaGovernorPssKb` | {'int': 3808} |
| `unrecognizedNodeProcesses` | {'int': 3808} |
| `unrecognizedNodePssKb` | {'int': 3808} |
| `webBotAuthPssKb` | {'int': 3808} |
| `windowRouterPssKb` | {'int': 3808} |
| `xfcePanelPssKb` | {'int': 3808} |
| `xvfbPssKb` | {'int': 3808} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 886} |
| `kind` | {'str': 886} |
| `source` | {'str': 886} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3808 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
