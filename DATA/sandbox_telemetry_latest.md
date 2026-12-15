# sandbox_telemetry_parse — 2026-12-15 15:08:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2698373 lines=5921
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2632 |
| `process_role_sample` | 2632 |
| `store_fuse_start` | 649 |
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
| `chromeBrowserPssKb` | {'int': 2632} |
| `chromeGpuPssKb` | {'int': 2632} |
| `chromeOtherPssKb` | {'int': 2632} |
| `chromeProcesses` | {'int': 2632} |
| `chromeProfiles` | {'int': 2632} |
| `chromeRendererMaxPssKb` | {'int': 2632} |
| `chromeRendererPssKb` | {'int': 2632} |
| `chromeRenderers` | {'int': 2632} |
| `chromeTabs` | {'int': 2632} |
| `chromeTabsProbedProfiles` | {'int': 2632} |
| `chromeUtilityPssKb` | {'int': 2632} |
| `desktopPssKb` | {'int': 2632} |
| `hostPssKb` | {'int': 2632} |
| `kind` | {'str': 2632} |
| `memAvailableKb` | {'int': 2632} |
| `memTotalKb` | {'int': 2632} |
| `otherPssKb` | {'int': 2632} |
| `processes` | {'int': 2632} |
| `pssFallbackProcesses` | {'int': 2632} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2632} |
| `boundedLogPssKb` | {'int': 2632} |
| `boxNodeOtherPssKb` | {'int': 2632} |
| `cookiePersistPssKb` | {'int': 2632} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2632} |
| `execDaemonWindowProcesses` | {'int': 2632} |
| `execDaemonWindowPssKb` | {'int': 2632} |
| `kind` | {'str': 2632} |
| `playwrightServerPssKb` | {'int': 2632} |
| `playwrightWorkerPssKb` | {'int': 2632} |
| `sandHostPssKb` | {'int': 2632} |
| `sessionSyncPssKb` | {'int': 2632} |
| `supervisorPssKb` | {'int': 2632} |
| `uaGovernorPssKb` | {'int': 2632} |
| `unrecognizedNodeProcesses` | {'int': 2632} |
| `unrecognizedNodePssKb` | {'int': 2632} |
| `webBotAuthPssKb` | {'int': 2632} |
| `windowRouterPssKb` | {'int': 2632} |
| `xfcePanelPssKb` | {'int': 2632} |
| `xvfbPssKb` | {'int': 2632} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 649} |
| `kind` | {'str': 649} |
| `source` | {'str': 649} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2632 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
