# sandbox_telemetry_parse — 2026-12-15 08:16:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2405219 lines=5281
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2347 |
| `process_role_sample` | 2347 |
| `store_fuse_start` | 579 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2347} |
| `chromeGpuPssKb` | {'int': 2347} |
| `chromeOtherPssKb` | {'int': 2347} |
| `chromeProcesses` | {'int': 2347} |
| `chromeProfiles` | {'int': 2347} |
| `chromeRendererMaxPssKb` | {'int': 2347} |
| `chromeRendererPssKb` | {'int': 2347} |
| `chromeRenderers` | {'int': 2347} |
| `chromeTabs` | {'int': 2347} |
| `chromeTabsProbedProfiles` | {'int': 2347} |
| `chromeUtilityPssKb` | {'int': 2347} |
| `desktopPssKb` | {'int': 2347} |
| `hostPssKb` | {'int': 2347} |
| `kind` | {'str': 2347} |
| `memAvailableKb` | {'int': 2347} |
| `memTotalKb` | {'int': 2347} |
| `otherPssKb` | {'int': 2347} |
| `processes` | {'int': 2347} |
| `pssFallbackProcesses` | {'int': 2347} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2347} |
| `boundedLogPssKb` | {'int': 2347} |
| `boxNodeOtherPssKb` | {'int': 2347} |
| `cookiePersistPssKb` | {'int': 2347} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2347} |
| `execDaemonWindowProcesses` | {'int': 2347} |
| `execDaemonWindowPssKb` | {'int': 2347} |
| `kind` | {'str': 2347} |
| `playwrightServerPssKb` | {'int': 2347} |
| `playwrightWorkerPssKb` | {'int': 2347} |
| `sandHostPssKb` | {'int': 2347} |
| `sessionSyncPssKb` | {'int': 2347} |
| `supervisorPssKb` | {'int': 2347} |
| `uaGovernorPssKb` | {'int': 2347} |
| `unrecognizedNodeProcesses` | {'int': 2347} |
| `unrecognizedNodePssKb` | {'int': 2347} |
| `webBotAuthPssKb` | {'int': 2347} |
| `windowRouterPssKb` | {'int': 2347} |
| `xfcePanelPssKb` | {'int': 2347} |
| `xvfbPssKb` | {'int': 2347} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 579} |
| `kind` | {'str': 579} |
| `source` | {'str': 579} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2347 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
