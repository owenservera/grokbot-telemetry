# sandbox_telemetry_parse — 2026-12-22 21:25:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7917726 lines=17177
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7724 |
| `process_role_sample` | 7724 |
| `store_fuse_start` | 1717 |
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
| `chromeBrowserPssKb` | {'int': 7724} |
| `chromeGpuPssKb` | {'int': 7724} |
| `chromeOtherPssKb` | {'int': 7724} |
| `chromeProcesses` | {'int': 7724} |
| `chromeProfiles` | {'int': 7724} |
| `chromeRendererMaxPssKb` | {'int': 7724} |
| `chromeRendererPssKb` | {'int': 7724} |
| `chromeRenderers` | {'int': 7724} |
| `chromeTabs` | {'int': 7724} |
| `chromeTabsProbedProfiles` | {'int': 7724} |
| `chromeUtilityPssKb` | {'int': 7724} |
| `desktopPssKb` | {'int': 7724} |
| `hostPssKb` | {'int': 7724} |
| `kind` | {'str': 7724} |
| `memAvailableKb` | {'int': 7724} |
| `memTotalKb` | {'int': 7724} |
| `otherPssKb` | {'int': 7724} |
| `processes` | {'int': 7724} |
| `pssFallbackProcesses` | {'int': 7724} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7724} |
| `boundedLogPssKb` | {'int': 7724} |
| `boxNodeOtherPssKb` | {'int': 7724} |
| `cookiePersistPssKb` | {'int': 7724} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7724} |
| `execDaemonWindowProcesses` | {'int': 7724} |
| `execDaemonWindowPssKb` | {'int': 7724} |
| `kind` | {'str': 7724} |
| `playwrightServerPssKb` | {'int': 7724} |
| `playwrightWorkerPssKb` | {'int': 7724} |
| `sandHostPssKb` | {'int': 7724} |
| `sessionSyncPssKb` | {'int': 7724} |
| `supervisorPssKb` | {'int': 7724} |
| `uaGovernorPssKb` | {'int': 7724} |
| `unrecognizedNodeProcesses` | {'int': 7724} |
| `unrecognizedNodePssKb` | {'int': 7724} |
| `webBotAuthPssKb` | {'int': 7724} |
| `windowRouterPssKb` | {'int': 7724} |
| `xfcePanelPssKb` | {'int': 7724} |
| `xvfbPssKb` | {'int': 7724} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1717} |
| `kind` | {'str': 1717} |
| `source` | {'str': 1717} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7724 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
