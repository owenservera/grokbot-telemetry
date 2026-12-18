# sandbox_telemetry_parse — 2026-12-18 13:48:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5850629 lines=12691
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5706 |
| `process_role_sample` | 5706 |
| `store_fuse_start` | 1269 |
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
| `chromeBrowserPssKb` | {'int': 5706} |
| `chromeGpuPssKb` | {'int': 5706} |
| `chromeOtherPssKb` | {'int': 5706} |
| `chromeProcesses` | {'int': 5706} |
| `chromeProfiles` | {'int': 5706} |
| `chromeRendererMaxPssKb` | {'int': 5706} |
| `chromeRendererPssKb` | {'int': 5706} |
| `chromeRenderers` | {'int': 5706} |
| `chromeTabs` | {'int': 5706} |
| `chromeTabsProbedProfiles` | {'int': 5706} |
| `chromeUtilityPssKb` | {'int': 5706} |
| `desktopPssKb` | {'int': 5706} |
| `hostPssKb` | {'int': 5706} |
| `kind` | {'str': 5706} |
| `memAvailableKb` | {'int': 5706} |
| `memTotalKb` | {'int': 5706} |
| `otherPssKb` | {'int': 5706} |
| `processes` | {'int': 5706} |
| `pssFallbackProcesses` | {'int': 5706} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5706} |
| `boundedLogPssKb` | {'int': 5706} |
| `boxNodeOtherPssKb` | {'int': 5706} |
| `cookiePersistPssKb` | {'int': 5706} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5706} |
| `execDaemonWindowProcesses` | {'int': 5706} |
| `execDaemonWindowPssKb` | {'int': 5706} |
| `kind` | {'str': 5706} |
| `playwrightServerPssKb` | {'int': 5706} |
| `playwrightWorkerPssKb` | {'int': 5706} |
| `sandHostPssKb` | {'int': 5706} |
| `sessionSyncPssKb` | {'int': 5706} |
| `supervisorPssKb` | {'int': 5706} |
| `uaGovernorPssKb` | {'int': 5706} |
| `unrecognizedNodeProcesses` | {'int': 5706} |
| `unrecognizedNodePssKb` | {'int': 5706} |
| `webBotAuthPssKb` | {'int': 5706} |
| `windowRouterPssKb` | {'int': 5706} |
| `xfcePanelPssKb` | {'int': 5706} |
| `xvfbPssKb` | {'int': 5706} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1269} |
| `kind` | {'str': 1269} |
| `source` | {'str': 1269} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5706 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
