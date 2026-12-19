# sandbox_telemetry_parse — 2026-12-19 02:30:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6383498 lines=13850
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6227 |
| `process_role_sample` | 6227 |
| `store_fuse_start` | 1386 |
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
| `chromeBrowserPssKb` | {'int': 6227} |
| `chromeGpuPssKb` | {'int': 6227} |
| `chromeOtherPssKb` | {'int': 6227} |
| `chromeProcesses` | {'int': 6227} |
| `chromeProfiles` | {'int': 6227} |
| `chromeRendererMaxPssKb` | {'int': 6227} |
| `chromeRendererPssKb` | {'int': 6227} |
| `chromeRenderers` | {'int': 6227} |
| `chromeTabs` | {'int': 6227} |
| `chromeTabsProbedProfiles` | {'int': 6227} |
| `chromeUtilityPssKb` | {'int': 6227} |
| `desktopPssKb` | {'int': 6227} |
| `hostPssKb` | {'int': 6227} |
| `kind` | {'str': 6227} |
| `memAvailableKb` | {'int': 6227} |
| `memTotalKb` | {'int': 6227} |
| `otherPssKb` | {'int': 6227} |
| `processes` | {'int': 6227} |
| `pssFallbackProcesses` | {'int': 6227} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6227} |
| `boundedLogPssKb` | {'int': 6227} |
| `boxNodeOtherPssKb` | {'int': 6227} |
| `cookiePersistPssKb` | {'int': 6227} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6227} |
| `execDaemonWindowProcesses` | {'int': 6227} |
| `execDaemonWindowPssKb` | {'int': 6227} |
| `kind` | {'str': 6227} |
| `playwrightServerPssKb` | {'int': 6227} |
| `playwrightWorkerPssKb` | {'int': 6227} |
| `sandHostPssKb` | {'int': 6227} |
| `sessionSyncPssKb` | {'int': 6227} |
| `supervisorPssKb` | {'int': 6227} |
| `uaGovernorPssKb` | {'int': 6227} |
| `unrecognizedNodeProcesses` | {'int': 6227} |
| `unrecognizedNodePssKb` | {'int': 6227} |
| `webBotAuthPssKb` | {'int': 6227} |
| `windowRouterPssKb` | {'int': 6227} |
| `xfcePanelPssKb` | {'int': 6227} |
| `xvfbPssKb` | {'int': 6227} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1386} |
| `kind` | {'str': 1386} |
| `source` | {'str': 1386} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6227 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
