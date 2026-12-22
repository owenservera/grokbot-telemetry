# sandbox_telemetry_parse — 2026-12-23 00:29:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8035395 lines=17437
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7838 |
| `process_role_sample` | 7838 |
| `store_fuse_start` | 1749 |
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
| `chromeBrowserPssKb` | {'int': 7838} |
| `chromeGpuPssKb` | {'int': 7838} |
| `chromeOtherPssKb` | {'int': 7838} |
| `chromeProcesses` | {'int': 7838} |
| `chromeProfiles` | {'int': 7838} |
| `chromeRendererMaxPssKb` | {'int': 7838} |
| `chromeRendererPssKb` | {'int': 7838} |
| `chromeRenderers` | {'int': 7838} |
| `chromeTabs` | {'int': 7838} |
| `chromeTabsProbedProfiles` | {'int': 7838} |
| `chromeUtilityPssKb` | {'int': 7838} |
| `desktopPssKb` | {'int': 7838} |
| `hostPssKb` | {'int': 7838} |
| `kind` | {'str': 7838} |
| `memAvailableKb` | {'int': 7838} |
| `memTotalKb` | {'int': 7838} |
| `otherPssKb` | {'int': 7838} |
| `processes` | {'int': 7838} |
| `pssFallbackProcesses` | {'int': 7838} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7838} |
| `boundedLogPssKb` | {'int': 7838} |
| `boxNodeOtherPssKb` | {'int': 7838} |
| `cookiePersistPssKb` | {'int': 7838} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7838} |
| `execDaemonWindowProcesses` | {'int': 7838} |
| `execDaemonWindowPssKb` | {'int': 7838} |
| `kind` | {'str': 7838} |
| `playwrightServerPssKb` | {'int': 7838} |
| `playwrightWorkerPssKb` | {'int': 7838} |
| `sandHostPssKb` | {'int': 7838} |
| `sessionSyncPssKb` | {'int': 7838} |
| `supervisorPssKb` | {'int': 7838} |
| `uaGovernorPssKb` | {'int': 7838} |
| `unrecognizedNodeProcesses` | {'int': 7838} |
| `unrecognizedNodePssKb` | {'int': 7838} |
| `webBotAuthPssKb` | {'int': 7838} |
| `windowRouterPssKb` | {'int': 7838} |
| `xfcePanelPssKb` | {'int': 7838} |
| `xvfbPssKb` | {'int': 7838} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1749} |
| `kind` | {'str': 1749} |
| `source` | {'str': 1749} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7838 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
