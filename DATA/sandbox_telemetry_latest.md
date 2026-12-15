# sandbox_telemetry_parse — 2026-12-15 03:47:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2208935 lines=4855
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2156 |
| `process_role_sample` | 2156 |
| `store_fuse_start` | 535 |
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
| `chromeBrowserPssKb` | {'int': 2156} |
| `chromeGpuPssKb` | {'int': 2156} |
| `chromeOtherPssKb` | {'int': 2156} |
| `chromeProcesses` | {'int': 2156} |
| `chromeProfiles` | {'int': 2156} |
| `chromeRendererMaxPssKb` | {'int': 2156} |
| `chromeRendererPssKb` | {'int': 2156} |
| `chromeRenderers` | {'int': 2156} |
| `chromeTabs` | {'int': 2156} |
| `chromeTabsProbedProfiles` | {'int': 2156} |
| `chromeUtilityPssKb` | {'int': 2156} |
| `desktopPssKb` | {'int': 2156} |
| `hostPssKb` | {'int': 2156} |
| `kind` | {'str': 2156} |
| `memAvailableKb` | {'int': 2156} |
| `memTotalKb` | {'int': 2156} |
| `otherPssKb` | {'int': 2156} |
| `processes` | {'int': 2156} |
| `pssFallbackProcesses` | {'int': 2156} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2156} |
| `boundedLogPssKb` | {'int': 2156} |
| `boxNodeOtherPssKb` | {'int': 2156} |
| `cookiePersistPssKb` | {'int': 2156} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2156} |
| `execDaemonWindowProcesses` | {'int': 2156} |
| `execDaemonWindowPssKb` | {'int': 2156} |
| `kind` | {'str': 2156} |
| `playwrightServerPssKb` | {'int': 2156} |
| `playwrightWorkerPssKb` | {'int': 2156} |
| `sandHostPssKb` | {'int': 2156} |
| `sessionSyncPssKb` | {'int': 2156} |
| `supervisorPssKb` | {'int': 2156} |
| `uaGovernorPssKb` | {'int': 2156} |
| `unrecognizedNodeProcesses` | {'int': 2156} |
| `unrecognizedNodePssKb` | {'int': 2156} |
| `webBotAuthPssKb` | {'int': 2156} |
| `windowRouterPssKb` | {'int': 2156} |
| `xfcePanelPssKb` | {'int': 2156} |
| `xvfbPssKb` | {'int': 2156} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 535} |
| `kind` | {'str': 535} |
| `source` | {'str': 535} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2156 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
