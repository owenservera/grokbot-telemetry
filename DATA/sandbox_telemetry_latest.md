# sandbox_telemetry_parse — 2026-12-15 06:56:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2348683 lines=5158
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2292 |
| `process_role_sample` | 2292 |
| `store_fuse_start` | 566 |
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
| `chromeBrowserPssKb` | {'int': 2292} |
| `chromeGpuPssKb` | {'int': 2292} |
| `chromeOtherPssKb` | {'int': 2292} |
| `chromeProcesses` | {'int': 2292} |
| `chromeProfiles` | {'int': 2292} |
| `chromeRendererMaxPssKb` | {'int': 2292} |
| `chromeRendererPssKb` | {'int': 2292} |
| `chromeRenderers` | {'int': 2292} |
| `chromeTabs` | {'int': 2292} |
| `chromeTabsProbedProfiles` | {'int': 2292} |
| `chromeUtilityPssKb` | {'int': 2292} |
| `desktopPssKb` | {'int': 2292} |
| `hostPssKb` | {'int': 2292} |
| `kind` | {'str': 2292} |
| `memAvailableKb` | {'int': 2292} |
| `memTotalKb` | {'int': 2292} |
| `otherPssKb` | {'int': 2292} |
| `processes` | {'int': 2292} |
| `pssFallbackProcesses` | {'int': 2292} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2292} |
| `boundedLogPssKb` | {'int': 2292} |
| `boxNodeOtherPssKb` | {'int': 2292} |
| `cookiePersistPssKb` | {'int': 2292} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2292} |
| `execDaemonWindowProcesses` | {'int': 2292} |
| `execDaemonWindowPssKb` | {'int': 2292} |
| `kind` | {'str': 2292} |
| `playwrightServerPssKb` | {'int': 2292} |
| `playwrightWorkerPssKb` | {'int': 2292} |
| `sandHostPssKb` | {'int': 2292} |
| `sessionSyncPssKb` | {'int': 2292} |
| `supervisorPssKb` | {'int': 2292} |
| `uaGovernorPssKb` | {'int': 2292} |
| `unrecognizedNodeProcesses` | {'int': 2292} |
| `unrecognizedNodePssKb` | {'int': 2292} |
| `webBotAuthPssKb` | {'int': 2292} |
| `windowRouterPssKb` | {'int': 2292} |
| `xfcePanelPssKb` | {'int': 2292} |
| `xvfbPssKb` | {'int': 2292} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 566} |
| `kind` | {'str': 566} |
| `source` | {'str': 566} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2292 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
