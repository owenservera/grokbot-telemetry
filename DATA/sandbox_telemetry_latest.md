# sandbox_telemetry_parse — 2026-12-15 09:27:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2453597 lines=5387
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2394 |
| `process_role_sample` | 2394 |
| `store_fuse_start` | 591 |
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
| `chromeBrowserPssKb` | {'int': 2394} |
| `chromeGpuPssKb` | {'int': 2394} |
| `chromeOtherPssKb` | {'int': 2394} |
| `chromeProcesses` | {'int': 2394} |
| `chromeProfiles` | {'int': 2394} |
| `chromeRendererMaxPssKb` | {'int': 2394} |
| `chromeRendererPssKb` | {'int': 2394} |
| `chromeRenderers` | {'int': 2394} |
| `chromeTabs` | {'int': 2394} |
| `chromeTabsProbedProfiles` | {'int': 2394} |
| `chromeUtilityPssKb` | {'int': 2394} |
| `desktopPssKb` | {'int': 2394} |
| `hostPssKb` | {'int': 2394} |
| `kind` | {'str': 2394} |
| `memAvailableKb` | {'int': 2394} |
| `memTotalKb` | {'int': 2394} |
| `otherPssKb` | {'int': 2394} |
| `processes` | {'int': 2394} |
| `pssFallbackProcesses` | {'int': 2394} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2394} |
| `boundedLogPssKb` | {'int': 2394} |
| `boxNodeOtherPssKb` | {'int': 2394} |
| `cookiePersistPssKb` | {'int': 2394} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2394} |
| `execDaemonWindowProcesses` | {'int': 2394} |
| `execDaemonWindowPssKb` | {'int': 2394} |
| `kind` | {'str': 2394} |
| `playwrightServerPssKb` | {'int': 2394} |
| `playwrightWorkerPssKb` | {'int': 2394} |
| `sandHostPssKb` | {'int': 2394} |
| `sessionSyncPssKb` | {'int': 2394} |
| `supervisorPssKb` | {'int': 2394} |
| `uaGovernorPssKb` | {'int': 2394} |
| `unrecognizedNodeProcesses` | {'int': 2394} |
| `unrecognizedNodePssKb` | {'int': 2394} |
| `webBotAuthPssKb` | {'int': 2394} |
| `windowRouterPssKb` | {'int': 2394} |
| `xfcePanelPssKb` | {'int': 2394} |
| `xvfbPssKb` | {'int': 2394} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 591} |
| `kind` | {'str': 591} |
| `source` | {'str': 591} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2394 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
