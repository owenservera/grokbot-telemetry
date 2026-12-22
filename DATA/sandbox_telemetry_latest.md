# sandbox_telemetry_parse — 2026-12-22 17:39:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7768310 lines=16850
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7579 |
| `process_role_sample` | 7579 |
| `store_fuse_start` | 1680 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7579} |
| `chromeGpuPssKb` | {'int': 7579} |
| `chromeOtherPssKb` | {'int': 7579} |
| `chromeProcesses` | {'int': 7579} |
| `chromeProfiles` | {'int': 7579} |
| `chromeRendererMaxPssKb` | {'int': 7579} |
| `chromeRendererPssKb` | {'int': 7579} |
| `chromeRenderers` | {'int': 7579} |
| `chromeTabs` | {'int': 7579} |
| `chromeTabsProbedProfiles` | {'int': 7579} |
| `chromeUtilityPssKb` | {'int': 7579} |
| `desktopPssKb` | {'int': 7579} |
| `hostPssKb` | {'int': 7579} |
| `kind` | {'str': 7579} |
| `memAvailableKb` | {'int': 7579} |
| `memTotalKb` | {'int': 7579} |
| `otherPssKb` | {'int': 7579} |
| `processes` | {'int': 7579} |
| `pssFallbackProcesses` | {'int': 7579} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7579} |
| `boundedLogPssKb` | {'int': 7579} |
| `boxNodeOtherPssKb` | {'int': 7579} |
| `cookiePersistPssKb` | {'int': 7579} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7579} |
| `execDaemonWindowProcesses` | {'int': 7579} |
| `execDaemonWindowPssKb` | {'int': 7579} |
| `kind` | {'str': 7579} |
| `playwrightServerPssKb` | {'int': 7579} |
| `playwrightWorkerPssKb` | {'int': 7579} |
| `sandHostPssKb` | {'int': 7579} |
| `sessionSyncPssKb` | {'int': 7579} |
| `supervisorPssKb` | {'int': 7579} |
| `uaGovernorPssKb` | {'int': 7579} |
| `unrecognizedNodeProcesses` | {'int': 7579} |
| `unrecognizedNodePssKb` | {'int': 7579} |
| `webBotAuthPssKb` | {'int': 7579} |
| `windowRouterPssKb` | {'int': 7579} |
| `xfcePanelPssKb` | {'int': 7579} |
| `xvfbPssKb` | {'int': 7579} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1680} |
| `kind` | {'str': 1680} |
| `source` | {'str': 1680} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7579 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
