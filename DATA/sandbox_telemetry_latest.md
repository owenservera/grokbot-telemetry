# sandbox_telemetry_parse — 2026-12-15 08:22:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2408323 lines=5288
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2350 |
| `process_role_sample` | 2350 |
| `store_fuse_start` | 580 |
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
| `chromeBrowserPssKb` | {'int': 2350} |
| `chromeGpuPssKb` | {'int': 2350} |
| `chromeOtherPssKb` | {'int': 2350} |
| `chromeProcesses` | {'int': 2350} |
| `chromeProfiles` | {'int': 2350} |
| `chromeRendererMaxPssKb` | {'int': 2350} |
| `chromeRendererPssKb` | {'int': 2350} |
| `chromeRenderers` | {'int': 2350} |
| `chromeTabs` | {'int': 2350} |
| `chromeTabsProbedProfiles` | {'int': 2350} |
| `chromeUtilityPssKb` | {'int': 2350} |
| `desktopPssKb` | {'int': 2350} |
| `hostPssKb` | {'int': 2350} |
| `kind` | {'str': 2350} |
| `memAvailableKb` | {'int': 2350} |
| `memTotalKb` | {'int': 2350} |
| `otherPssKb` | {'int': 2350} |
| `processes` | {'int': 2350} |
| `pssFallbackProcesses` | {'int': 2350} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2350} |
| `boundedLogPssKb` | {'int': 2350} |
| `boxNodeOtherPssKb` | {'int': 2350} |
| `cookiePersistPssKb` | {'int': 2350} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2350} |
| `execDaemonWindowProcesses` | {'int': 2350} |
| `execDaemonWindowPssKb` | {'int': 2350} |
| `kind` | {'str': 2350} |
| `playwrightServerPssKb` | {'int': 2350} |
| `playwrightWorkerPssKb` | {'int': 2350} |
| `sandHostPssKb` | {'int': 2350} |
| `sessionSyncPssKb` | {'int': 2350} |
| `supervisorPssKb` | {'int': 2350} |
| `uaGovernorPssKb` | {'int': 2350} |
| `unrecognizedNodeProcesses` | {'int': 2350} |
| `unrecognizedNodePssKb` | {'int': 2350} |
| `webBotAuthPssKb` | {'int': 2350} |
| `windowRouterPssKb` | {'int': 2350} |
| `xfcePanelPssKb` | {'int': 2350} |
| `xvfbPssKb` | {'int': 2350} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 580} |
| `kind` | {'str': 580} |
| `source` | {'str': 580} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2350 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
