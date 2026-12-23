# sandbox_telemetry_parse — 2026-12-23 02:46:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8130074 lines=17643
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7930 |
| `process_role_sample` | 7930 |
| `store_fuse_start` | 1771 |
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
| `chromeBrowserPssKb` | {'int': 7930} |
| `chromeGpuPssKb` | {'int': 7930} |
| `chromeOtherPssKb` | {'int': 7930} |
| `chromeProcesses` | {'int': 7930} |
| `chromeProfiles` | {'int': 7930} |
| `chromeRendererMaxPssKb` | {'int': 7930} |
| `chromeRendererPssKb` | {'int': 7930} |
| `chromeRenderers` | {'int': 7930} |
| `chromeTabs` | {'int': 7930} |
| `chromeTabsProbedProfiles` | {'int': 7930} |
| `chromeUtilityPssKb` | {'int': 7930} |
| `desktopPssKb` | {'int': 7930} |
| `hostPssKb` | {'int': 7930} |
| `kind` | {'str': 7930} |
| `memAvailableKb` | {'int': 7930} |
| `memTotalKb` | {'int': 7930} |
| `otherPssKb` | {'int': 7930} |
| `processes` | {'int': 7930} |
| `pssFallbackProcesses` | {'int': 7930} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7930} |
| `boundedLogPssKb` | {'int': 7930} |
| `boxNodeOtherPssKb` | {'int': 7930} |
| `cookiePersistPssKb` | {'int': 7930} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7930} |
| `execDaemonWindowProcesses` | {'int': 7930} |
| `execDaemonWindowPssKb` | {'int': 7930} |
| `kind` | {'str': 7930} |
| `playwrightServerPssKb` | {'int': 7930} |
| `playwrightWorkerPssKb` | {'int': 7930} |
| `sandHostPssKb` | {'int': 7930} |
| `sessionSyncPssKb` | {'int': 7930} |
| `supervisorPssKb` | {'int': 7930} |
| `uaGovernorPssKb` | {'int': 7930} |
| `unrecognizedNodeProcesses` | {'int': 7930} |
| `unrecognizedNodePssKb` | {'int': 7930} |
| `webBotAuthPssKb` | {'int': 7930} |
| `windowRouterPssKb` | {'int': 7930} |
| `xfcePanelPssKb` | {'int': 7930} |
| `xvfbPssKb` | {'int': 7930} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1771} |
| `kind` | {'str': 1771} |
| `source` | {'str': 1771} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7930 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
