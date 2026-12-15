# sandbox_telemetry_parse — 2026-12-15 09:30:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2455694 lines=5392
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2396 |
| `process_role_sample` | 2396 |
| `store_fuse_start` | 592 |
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
| `chromeBrowserPssKb` | {'int': 2396} |
| `chromeGpuPssKb` | {'int': 2396} |
| `chromeOtherPssKb` | {'int': 2396} |
| `chromeProcesses` | {'int': 2396} |
| `chromeProfiles` | {'int': 2396} |
| `chromeRendererMaxPssKb` | {'int': 2396} |
| `chromeRendererPssKb` | {'int': 2396} |
| `chromeRenderers` | {'int': 2396} |
| `chromeTabs` | {'int': 2396} |
| `chromeTabsProbedProfiles` | {'int': 2396} |
| `chromeUtilityPssKb` | {'int': 2396} |
| `desktopPssKb` | {'int': 2396} |
| `hostPssKb` | {'int': 2396} |
| `kind` | {'str': 2396} |
| `memAvailableKb` | {'int': 2396} |
| `memTotalKb` | {'int': 2396} |
| `otherPssKb` | {'int': 2396} |
| `processes` | {'int': 2396} |
| `pssFallbackProcesses` | {'int': 2396} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2396} |
| `boundedLogPssKb` | {'int': 2396} |
| `boxNodeOtherPssKb` | {'int': 2396} |
| `cookiePersistPssKb` | {'int': 2396} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2396} |
| `execDaemonWindowProcesses` | {'int': 2396} |
| `execDaemonWindowPssKb` | {'int': 2396} |
| `kind` | {'str': 2396} |
| `playwrightServerPssKb` | {'int': 2396} |
| `playwrightWorkerPssKb` | {'int': 2396} |
| `sandHostPssKb` | {'int': 2396} |
| `sessionSyncPssKb` | {'int': 2396} |
| `supervisorPssKb` | {'int': 2396} |
| `uaGovernorPssKb` | {'int': 2396} |
| `unrecognizedNodeProcesses` | {'int': 2396} |
| `unrecognizedNodePssKb` | {'int': 2396} |
| `webBotAuthPssKb` | {'int': 2396} |
| `windowRouterPssKb` | {'int': 2396} |
| `xfcePanelPssKb` | {'int': 2396} |
| `xvfbPssKb` | {'int': 2396} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 592} |
| `kind` | {'str': 592} |
| `source` | {'str': 592} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2396 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
