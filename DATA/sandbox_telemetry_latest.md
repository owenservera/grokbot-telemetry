# sandbox_telemetry_parse — 2026-12-15 16:26:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2754998 lines=6045
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2687 |
| `process_role_sample` | 2687 |
| `store_fuse_start` | 661 |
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
| `chromeBrowserPssKb` | {'int': 2687} |
| `chromeGpuPssKb` | {'int': 2687} |
| `chromeOtherPssKb` | {'int': 2687} |
| `chromeProcesses` | {'int': 2687} |
| `chromeProfiles` | {'int': 2687} |
| `chromeRendererMaxPssKb` | {'int': 2687} |
| `chromeRendererPssKb` | {'int': 2687} |
| `chromeRenderers` | {'int': 2687} |
| `chromeTabs` | {'int': 2687} |
| `chromeTabsProbedProfiles` | {'int': 2687} |
| `chromeUtilityPssKb` | {'int': 2687} |
| `desktopPssKb` | {'int': 2687} |
| `hostPssKb` | {'int': 2687} |
| `kind` | {'str': 2687} |
| `memAvailableKb` | {'int': 2687} |
| `memTotalKb` | {'int': 2687} |
| `otherPssKb` | {'int': 2687} |
| `processes` | {'int': 2687} |
| `pssFallbackProcesses` | {'int': 2687} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2687} |
| `boundedLogPssKb` | {'int': 2687} |
| `boxNodeOtherPssKb` | {'int': 2687} |
| `cookiePersistPssKb` | {'int': 2687} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2687} |
| `execDaemonWindowProcesses` | {'int': 2687} |
| `execDaemonWindowPssKb` | {'int': 2687} |
| `kind` | {'str': 2687} |
| `playwrightServerPssKb` | {'int': 2687} |
| `playwrightWorkerPssKb` | {'int': 2687} |
| `sandHostPssKb` | {'int': 2687} |
| `sessionSyncPssKb` | {'int': 2687} |
| `supervisorPssKb` | {'int': 2687} |
| `uaGovernorPssKb` | {'int': 2687} |
| `unrecognizedNodeProcesses` | {'int': 2687} |
| `unrecognizedNodePssKb` | {'int': 2687} |
| `webBotAuthPssKb` | {'int': 2687} |
| `windowRouterPssKb` | {'int': 2687} |
| `xfcePanelPssKb` | {'int': 2687} |
| `xvfbPssKb` | {'int': 2687} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 661} |
| `kind` | {'str': 661} |
| `source` | {'str': 661} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2687 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
