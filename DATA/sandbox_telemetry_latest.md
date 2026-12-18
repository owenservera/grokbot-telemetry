# sandbox_telemetry_parse — 2026-12-18 11:28:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5759171 lines=12487
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5617 |
| `process_role_sample` | 5617 |
| `store_fuse_start` | 1243 |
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
| `chromeBrowserPssKb` | {'int': 5617} |
| `chromeGpuPssKb` | {'int': 5617} |
| `chromeOtherPssKb` | {'int': 5617} |
| `chromeProcesses` | {'int': 5617} |
| `chromeProfiles` | {'int': 5617} |
| `chromeRendererMaxPssKb` | {'int': 5617} |
| `chromeRendererPssKb` | {'int': 5617} |
| `chromeRenderers` | {'int': 5617} |
| `chromeTabs` | {'int': 5617} |
| `chromeTabsProbedProfiles` | {'int': 5617} |
| `chromeUtilityPssKb` | {'int': 5617} |
| `desktopPssKb` | {'int': 5617} |
| `hostPssKb` | {'int': 5617} |
| `kind` | {'str': 5617} |
| `memAvailableKb` | {'int': 5617} |
| `memTotalKb` | {'int': 5617} |
| `otherPssKb` | {'int': 5617} |
| `processes` | {'int': 5617} |
| `pssFallbackProcesses` | {'int': 5617} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5617} |
| `boundedLogPssKb` | {'int': 5617} |
| `boxNodeOtherPssKb` | {'int': 5617} |
| `cookiePersistPssKb` | {'int': 5617} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5617} |
| `execDaemonWindowProcesses` | {'int': 5617} |
| `execDaemonWindowPssKb` | {'int': 5617} |
| `kind` | {'str': 5617} |
| `playwrightServerPssKb` | {'int': 5617} |
| `playwrightWorkerPssKb` | {'int': 5617} |
| `sandHostPssKb` | {'int': 5617} |
| `sessionSyncPssKb` | {'int': 5617} |
| `supervisorPssKb` | {'int': 5617} |
| `uaGovernorPssKb` | {'int': 5617} |
| `unrecognizedNodeProcesses` | {'int': 5617} |
| `unrecognizedNodePssKb` | {'int': 5617} |
| `webBotAuthPssKb` | {'int': 5617} |
| `windowRouterPssKb` | {'int': 5617} |
| `xfcePanelPssKb` | {'int': 5617} |
| `xvfbPssKb` | {'int': 5617} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1243} |
| `kind` | {'str': 1243} |
| `source` | {'str': 1243} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5617 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
