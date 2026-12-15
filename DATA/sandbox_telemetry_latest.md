# sandbox_telemetry_parse — 2026-12-15 15:53:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2734191 lines=5997
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2667 |
| `process_role_sample` | 2667 |
| `store_fuse_start` | 655 |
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
| `chromeBrowserPssKb` | {'int': 2667} |
| `chromeGpuPssKb` | {'int': 2667} |
| `chromeOtherPssKb` | {'int': 2667} |
| `chromeProcesses` | {'int': 2667} |
| `chromeProfiles` | {'int': 2667} |
| `chromeRendererMaxPssKb` | {'int': 2667} |
| `chromeRendererPssKb` | {'int': 2667} |
| `chromeRenderers` | {'int': 2667} |
| `chromeTabs` | {'int': 2667} |
| `chromeTabsProbedProfiles` | {'int': 2667} |
| `chromeUtilityPssKb` | {'int': 2667} |
| `desktopPssKb` | {'int': 2667} |
| `hostPssKb` | {'int': 2667} |
| `kind` | {'str': 2667} |
| `memAvailableKb` | {'int': 2667} |
| `memTotalKb` | {'int': 2667} |
| `otherPssKb` | {'int': 2667} |
| `processes` | {'int': 2667} |
| `pssFallbackProcesses` | {'int': 2667} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2667} |
| `boundedLogPssKb` | {'int': 2667} |
| `boxNodeOtherPssKb` | {'int': 2667} |
| `cookiePersistPssKb` | {'int': 2667} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2667} |
| `execDaemonWindowProcesses` | {'int': 2667} |
| `execDaemonWindowPssKb` | {'int': 2667} |
| `kind` | {'str': 2667} |
| `playwrightServerPssKb` | {'int': 2667} |
| `playwrightWorkerPssKb` | {'int': 2667} |
| `sandHostPssKb` | {'int': 2667} |
| `sessionSyncPssKb` | {'int': 2667} |
| `supervisorPssKb` | {'int': 2667} |
| `uaGovernorPssKb` | {'int': 2667} |
| `unrecognizedNodeProcesses` | {'int': 2667} |
| `unrecognizedNodePssKb` | {'int': 2667} |
| `webBotAuthPssKb` | {'int': 2667} |
| `windowRouterPssKb` | {'int': 2667} |
| `xfcePanelPssKb` | {'int': 2667} |
| `xvfbPssKb` | {'int': 2667} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 655} |
| `kind` | {'str': 655} |
| `source` | {'str': 655} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2667 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
